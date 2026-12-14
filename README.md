# sluss

Web APIs for [Fors](https://fors.sebastianvallin.se/docs/) from plain functions, in the
style of ASP.NET's minimal APIs. A handler is a function with typed parameters and a
typed result; sluss reads its signature while compiling and writes the glue around
it, so handlers never touch a request.

```fors
use pkg.sluss
use std.json

struct User: json.Jsonable { id: int, name: string }
struct NewUser: json.Jsonable { name: string }

enum ApiError: json.Jsonable { NotFound, NameTaken }

impl sluss.Problem for ApiError {
  fn status(e: ApiError): int { e >> match { NotFound { 404 } NameTaken { 409 } } }
}

struct Db { users: [int: User] = [:] }
struct Services { db: Db }

fn get_user(id: int, db: Db): Result[User, ApiError] {
  db.users >> get(id) ?? return Err(NotFound) -> user
  Ok(user)
}

fn search(q: string, page: int?, db: Db): [User] { … }

fn create_user(body: NewUser, db: Db): Result[User, ApiError] { … }

sluss.app(Services(db: Db()))
  >> sluss.get("/users/:id", get_user)
  >> sluss.get("/users", search)
  >> sluss.post("/users", create_user)
  >> sluss.wrap(http.logged)
  >> sluss.serve(8080)
```

## Parameters

Each parameter is, in this order:

| Parameter | From |
| --- | --- |
| `request: http.Request` | the request itself |
| named like a wildcard (`id` for `:id`, `path` for `*path`) | the route, an `int` or a `string` (400 when it isn't one) |
| a type that is a field's type of the app's services (`db: Db`) | the services, given to `sluss.app` |
| a type `T` a services field makes, `fn(Request): Result[T, Response]` (`user: User`) | made from the request by that function; its `Err` is the answer instead |
| a type implementing `sluss.FromRequest` (`user: User`) | made from the request; its `Err` is the answer instead |
| an `int`, `string`, `float` or `bool` | the query; required, or none when absent if optional (`page: int?`) |
| a struct deriving `sluss.Query` | its fields, from the query (and the route, for one named like a wildcard) |
| a struct | the body, read as JSON (400 when it doesn't fit) |

A route wildcard the handler has no parameter for is a compile error at the route:

```
error: the route /users/:idd has 'idd', but get_user has no parameter named so
   ┌─ main.fors:35:6
   │
35 │   >> sluss.get("/users/:idd", get_user)
   │      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Mistakes in what a handler takes or gives are compile errors at the route too: a body type
that isn't Jsonable, an error type without a `sluss.Problem` impl, a result that can't be
answered as JSON.

## Values made from the request

A value worked out per request, such as the user a token names, is a type implementing
`sluss.FromRequest`. Every handler taking one gets it, and when it can't be made its `Err` is
the answer, without the handler running:

```fors
impl sluss.FromRequest for User {
  fn from_request(request: http.Request): Result[User, http.Response] {
    request >> http.header("authorization") ?? return Err(sluss.problem(401, "sign in")) -> token
    db.db >> sqlite.query_one("select id, name from users where token = ?", token) -> found: Result[User?, sqlite.SqlError]
    found >> match {
      Ok(user) { if user -> u { Ok(u) } else { Err(sluss.problem(403, "who are you?")) } }
      Err(_) { Err(sluss.problem(500, "the database failed")) }
    }
  }
}

fn me(user: User): User { user }
```

`from_request` gets only the request. When making the value needs what the app is set up
with (its database, an authentication setup, keys fetched at startup), give the services a
function making it instead, a closure over those:

```fors fragment
struct Services {
  db: sqlite.Db
  user: fn(http.Request): Result[User, http.Response]
}

fn services(db: sqlite.Db): Services {
  Services(
    db: db,
    user: fn(request) {
      request >> sluss.bearer ?? return Err(sluss.problem(401, "sign in")) -> token
      db >> sqlite.query_one("select id, name from users where token = ?", token) -> found: Result[User?, sqlite.SqlError]
      found >> match {
        Ok(user) { if user -> u { Ok(u) } else { Err(sluss.problem(403, "who are you?")) } }
        Err(_) { Err(sluss.problem(500, "the database failed")) }
      }
    },
  )
}

fn me(user: User): User { user }
```

A handler taking a `User` gets what `services.user` makes of the request, as for a
`FromRequest`. A function giving `Result[User?, Response]` makes a `user: User?` parameter,
for routes open to anyone that say more to someone signed in.

Such a parameter is neither a query parameter nor the body in the OpenAPI document.

## Tokens

`sluss.jwt` signs and checks JSON web tokens (HS256, RFC 7519): a struct of claims becomes a
token only the holder of the secret could have made, which a client keeps and sends back.
`sluss.bearer` reads one from `Authorization: Bearer …`, so a `FromRequest` checking it is a
few lines:

```fors fragment
use pkg.sluss.jwt

struct Claims: json.Jsonable { sub: int, name: string }

# 32 random bytes or more, kept out of the code
"JWT_SECRET" >> env.get >> expect("set JWT_SECRET") >> bytes -> secret

# after checking a password with crypto.verify_password
Claims(sub: user.id, name: user.name) >> jwt.sign(secret, durations.hours(12)) -> token

@sluss.Auth(scheme: sluss.Bearer)
struct User { id: int, name: string }

impl sluss.FromRequest for User {
  fn from_request(request: http.Request): Result[User, http.Response] {
    request >> sluss.bearer ?? return Err(sluss.problem(401, "sign in")) -> token
    token >> jwt.verify(secret) -> checked: Result[Claims, jwt.TokenError]
    checked >> results.map_error(fn(e) { sluss.problem(401, e >> jwt.describe) })? -> claims
    Ok(User(id: claims.sub, name: claims.name))
  }
}
```

`jwt.sign(claims, secret, lifetime)` adds `iat` and `exp` (seconds since 1970).
`jwt.verify(token, secret)` gives the claims, read as the type wanted where it stands, or a
`jwt.TokenError`: `Malformed`, `Unsupported` (any algorithm but HS256, so `none` is
refused), `BadSignature` (compared in constant time), `Expired`, `NotYetValid` (before its
`nbf`) or `Claims` (signed, but not the type wanted); `jwt.describe` puts one in words. The
same token can go in a cookie instead: `http.with_cookie` sets it, `http.cookies(request)`
reads it back (and `@sluss.Auth(scheme: sluss.Cookie, name: "session")` describes it).

## Results

| Result | Response |
| --- | --- |
| `http.Response` | as it is |
| `none` | 204 |
| `Result[T, E]` | `Ok` as its value alone would be (`none` is 204, a `Response` as it is); `Err` as a problem with `E`'s `sluss.Problem` status, the error under `error` |
| `sluss.Answer[T]` | its value as JSON, with its status (200 unless set) and headers |
| anything else Jsonable | 200 with JSON |

`sluss.Answer` is for an answer with more than its value, and keeps the value's type, so the
OpenAPI document still describes it (a raw `http.Response` can only be described as any
response). It works inside a `Result` too:

```fors fragment
fn create_item(item: NewItem, store: Store): Result[sluss.Answer[Item], ApiError] {
  store >> add(item)? -> made
  Ok(made >> sluss.answer >> sluss.with_status(201) >> sluss.with_header("Location", "/items/{made.id}"))
}
```

## Errors

Every error is answered in RFC 9457's problem+json (`application/problem+json`):

```json
{"type": "about:blank", "title": "Bad Request", "status": 400, "detail": "'id' must be a whole number, found \"x\""}
```

sluss's own errors (a wildcard or query parameter that doesn't fit, a body that can't be read)
have the reason as `detail`; a handler's `Err` has its error as JSON under `error`
(`{"title": "Not Found", "status": 404, "error": "not_found", …}`); and an error response
written as plain text (`"sign in" >> http.text >> http.with_status(401)`, the router's 404
and 405) becomes a problem with its text as `detail`. `sluss.problem(401, "sign in")` makes
one directly. A crash inside a handler is a bare 500, its details written to stderr only.
The OpenAPI document describes error responses with a `Problem` schema.

## Validation

A body whose type has rules from the
[validation](https://github.com/forslang/validation) package is checked before the handler
runs, so the handler only ever gets a valid value. Give the type its rules once, by
implementing `validation.Validate`:

```fors fragment
use pkg.validation
use pkg.validation.{at_least, chars, done, email, field}

struct NewUser: json.Jsonable { user_name: string, email: string, age: int }

impl validation.Validate for NewUser {
  fn rules(): validation.Rules[NewUser] {
    validation.of(NewUser)
      >> field("user_name") >> chars(2..=20)
      >> field("email") >> email
      >> field("age") >> at_least(13)
      >> done
  }
}

fn create_user(user: NewUser, store: Store): Result[User, ApiError] { … }
```

A body that breaks its rules is answered 422 with every problem at once, each at its path as
the JSON names it (`userName` under `@json.Names(fields: json.Camel)`, `address.zip`,
`lines[1].amount`):

```json
{"type": "about:blank", "title": "Unprocessable Content", "status": 422,
 "detail": "the body has 2 problems",
 "errors": [{"path": "user_name", "message": "has 1 characters, not from 2 to 20"},
            {"path": "age", "message": "is 7, less than 13"}]}
```

A body that isn't JSON, or isn't the type's shape, is still a 400. The OpenAPI document
describes what the rules check on each field (`minLength`, `maxLength`, `minimum`,
`maximum`, `minItems`, `maxItems`, `format: email`, `enum`, and `pattern` for `matches`,
anchored so the whole text must match) and lists the 422 for routes whose
body has rules.

Query and path parameters with rules go in a struct deriving `sluss.Query`, read field by
field from the query string, a field named like a route wildcard from the path. A field with a
default or an optional type may be left out:

```fors fragment
struct Paging: sluss.Query { limit: int = 20, page: int = 1, search: string? = none }

impl validation.Validate for Paging {
  fn rules(): validation.Rules[Paging] {
    validation.of(Paging)
      >> field("limit") >> within(1..=100)
      >> field("page") >> at_least(1)
      >> done
  }
}

fn list_items(paging: Paging, store: Store): [Item] { … paging.limit … }
```

`?limit=500` is a 422 (`"the query has a problem"`, its path `limit`), `?limit=many` a 400. In
the OpenAPI document each field is a parameter of its own, with its rules and its default. A
field left out is missing, not null, so an optional one is described by its type alone. A Query struct's
fields are ints, floats, text or bools, optional or not; anything else is a compile error.

## Serving

`sluss.serve(app, 8080)` listens on this machine only (`127.0.0.1`). To be reachable from
elsewhere, as behind a proxy or in a container, give the address:
`app >> sluss.serve_on(http.Server(port: 8080, host: "0.0.0.0"))`.

### Under a base path

Behind a proxy that sends only `/api/…` to the API, serve the whole API under that path:

```fors
env.get("BASE_PATH") ?? "" -> base

sluss.app(services)
  >> sluss.group("/v1", fn(v1) { v1 >> sluss.get("/users/:id", get_user) })
  >> sluss.with_openapi("/openapi.json", "Users", "1.0")
  >> sluss.with_docs("/docs")
  >> sluss.base_path(base)
  >> sluss.serve_on(http.Server(port: 8080, host: "0.0.0.0"))
```

With `BASE_PATH=/api`, `/api/v1/users/7` reaches the route `/v1/users/:id`, the document is at
`/api/openapi.json` and the docs page at `/api/docs`, loading the document from there. The
document lists `/api` as its server and keeps its paths as the routes are written
(`/v1/users/{id}`), so the docs page's requests go to the right place. Anything outside `/api`
is a 404. Middleware sees the full path. Without the variable, or with `""` or `/`, the API is
at the root, as tests usually call it.

## OpenAPI

The routes describe themselves: `app >> sluss.openapi("Users", "1.0")` gives an OpenAPI
3.1 document as `Json`, and `app >> sluss.with_openapi("/openapi.json", "Users", "1.0")`
serves it, describing every route wherever it stands in the flow. It holds each route's path parameters,
query parameters (required unless optional), body, and responses: the `Ok` type, a 204
for `none`, and for an `Err` whose type is a plain enum with a `sluss.Problem` impl, a
response per case at its status. The structs and enums a route takes or gives are
components, written as `json.Jsonable` writes them (`@json.Key` and `@json.Names`
included).

`app >> sluss.with_docs("/docs")` serves a page showing the document with
[Scalar](https://scalar.com)'s API reference, where each route can be tried out. The page
loads Scalar from jsDelivr, so the browser needs to reach it. It shows the document
`with_openapi` serves, or, without one, a document served at `/docs/openapi.json`. Both are
served with `cache-control: no-cache`, so a restarted server's document is the one shown.

The page's authentication starts on the schemes the routes' `@sluss.Auth` types use that a
reader pastes something into (a bearer token, basic credentials, a header), so trying a route
asks only for the key. A cookie scheme isn't chosen: the browser sends the cookie itself.

Types inside others (a field's type, a list's items, a case's values) are components too,
all the way down. `std.time`'s types are described as the JSON they write: a `Timestamp` as a
`date-time` string, a `Date` as a `date`, a `Time` and a `DateTime` as strings, a `Duration`
as an integer of nanoseconds. An enum whose cases hold values is one of an object per case,
told apart by its `type`.

A handler can say more about its route with `@sluss.Doc`, and a `FromRequest` type how a
request proves who sent it with `@sluss.Auth`, which marks every route taking one as needing
it (with a 401 answer) and adds the scheme to the document:

```fors fragment
@sluss.Auth(scheme: sluss.Bearer)
struct User { id: int, name: string }

@sluss.Doc(summary: "The signed-in user", description: "From the bearer token.")
fn me(user: User): User { user }
```

`sluss.Basic` is the other scheme in `Authorization`; `sluss.Header` and `sluss.Cookie` name
theirs, `@sluss.Auth(scheme: sluss.Header, name: "X-Api-Key")`. `@sluss.Auth` only describes:
checking the request is still `from_request`'s work.

`@sluss.Doc` also says what the document can't see by itself: `errors` lists the cases of
the handler's error enum it can actually fail with (every case without it; a name that isn't
a case is a compile error at the route, and so is `errors` on a handler whose error isn't such
an enum, or that returns no `Result`: say its answers with `responses`), and `headers` the
headers its answer has, each with what it says:

```fors fragment
@sluss.Doc(errors: ["NotFound"], headers: ["x-total-count": "how many items there are in all"])
fn list_items(paging: Paging, store: Store): Result[sluss.Answer[[Item]], ApiError] { … }
```

The rest of what it can say: `status` is the status it succeeds with when it sets one itself
(`@sluss.Doc(status: 201)` beside `sluss.with_status(201)`; 204 for `none` and 200 otherwise),
`responses` adds answers sluss can't see, each a status with what it means, answered as a
problem (`responses: [403: "the key can't do this"]`, from a `FromRequest`), and `tags` gives
the route tags in place of its group's (each once). A response is described by its status's
reason ("OK", "Created", "No Content"), an error with the cases answered with it: "Not Found
(not_found)"; what `responses` says of the same status follows: "Forbidden (cross_site); the
key can't do this".

### Leaving routes out

A route the document's readers shouldn't see (an admin's, or one only your own front end
calls) can be left out of the document and the docs page: `@sluss.Doc(hidden: true)` for one
route, `sluss.hidden` for a whole group, wherever in the group it stands:

```fors fragment
sluss.app(services)
  >> sluss.group("/v1", fn(v1) {
    v1
      >> sluss.get("/forecast", forecast)
      >> sluss.group("/admin", fn(admin) {
        admin >> sluss.hidden >> sluss.get("/users", list_users) >> sluss.delete("/users/:id", remove_user)
      })
  })
```

The types and `@sluss.Auth` schemes only hidden routes use are left out too. Hidden routes are
still answered: this keeps them out of what readers see, it doesn't keep anyone from calling
them, which their `FromRequest` types still have to.

## Route groups

`sluss.group(prefix, fn(app) { … })` puts routes under a prefix, with middleware of
their own:

```fors fragment
sluss.app(services)
  >> sluss.get("/health", health)
  >> sluss.group("/users/:user", fn(users) {
    users
      >> sluss.wrap(signed_in)
      >> sluss.get("/posts", list_posts)
      >> sluss.post("/posts", add_post)
  })
```

A wildcard in the prefix is a parameter like any other (`user: int` in `list_posts`), the
group's middleware wraps only its own routes, groups nest, and in the OpenAPI document a
group's routes are tagged with the last plain part of its prefix (`users` above; a nested
group's own prefix wins, and a route's own `tags` win over both).

## Mounting a handler

`sluss.mount(pattern, handler)` routes a pattern's requests, whatever their method, to a plain
`http.Handler` made elsewhere: an authentication handler, or one serving files.

```fors
app >> sluss.mount("/auth/*rest", tull.handler(auth))
```

Inside a group the pattern is under its prefix. These requests aren't in the OpenAPI document.

## Middleware and tests

`sluss.wrap` takes any `fn(http.Handler): http.Handler`, such as `http.logged`. Middleware
that takes more than the handler goes in a lambda:
`sluss.wrap(fn(h) { h >> http.cors(["*"]) })`. `app >> sluss.handler` gives the API as an
`http.Handler`, so a test calls it with `http.request(…)` and no server; see `tests/`.

## Using it

In your `fors.project`:

```fors
dependencies: ["sluss": Dependency(git: "https://github.com/forslang/sluss", version: "0.1.23")],
```

then `use pkg.sluss`.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
