# Kotlin scope functions: `let`, `run`, `with`, `apply`, `also`

A **scope function** runs a lambda with an object as its context, so the object's name needn't be repeated.
The five differ in only two ways: how the lambda refers to the object (`this` or `it`),
and what the call returns (the lambda's result or the object itself).

## 1. Choosing one

| | Object is `this` | Object is `it` |
| --- | --- | --- |
| **Returns the lambda result** | `run`, `with` | `let` |
| **Returns the object** | `apply` | `also` |

| Function | Typical use |
| --- | --- |
| `let` | Run code only if a value is non-null (`?.let`); transform a value |
| `run` | Call several members, then compute a result |
| `with` | Same as `run`, for an object that is known to be non-null |
| `apply` | Configure a new object |
| `also` | Side effects in a chain: logging, checks |

+ Prefer **`this`** when the block mostly calls members of the object.
+ Prefer **`it`** when the object is mostly passed as an argument, or when the block also needs the outer `this`.
  `it` can be renamed: `{ user -> ... }`.

## 2. Examples

### 2.1 `let`: `it`, returns the lambda result

```kotlin
val rawInput: String? = "  kotlin scope functions  "

val formatted: String? = rawInput?.trim()?.let { cleaned ->
    println("Cleaned: '$cleaned'")
    cleaned.uppercase()
}
```

### 2.2 `run`: `this`, returns the lambda result

```kotlin
data class ServerConfig(val host: String, val port: Int)

val endpoint: String = ServerConfig("api.example.com", 443).run {
    "https://$host:$port/v1"
}
```

`run` also exists without an object. It then just groups statements and keeps local variables out of the outer scope:

```kotlin
val timeoutMs = run {
    val seconds = 5
    seconds * 1000
}
```

### 2.3 `with`: `this`, returns the lambda result

`with` isn't an extension function: the object is passed as an argument, so `?.` can't be used with it.

```kotlin
val metrics = listOf(12, 18, 25, 30)

val summary = with(metrics) {
    "count=$size, min=${min()}, max=${max()}"
}
```

`min()` and `max()` throw on an empty list; `minOrNull()` and `maxOrNull()` return `null` instead.

### 2.4 `apply`: `this`, returns the object

```kotlin
class Request {
    var url = ""
    var timeoutMs = 1000
    val headers = mutableMapOf<String, String>()
}

val request = Request().apply {
    url = "https://example.com/data"
    timeoutMs = 5000
    headers["Accept"] = "application/json"
}
```

Common on Android for objects that are set up after construction, e.g. `Intent(...).apply { putExtra(...) }`.

### 2.5 `also`: `it`, returns the object

```kotlin
val tokens = listOf("auth", "read", "write")
    .also { println("Token count: ${it.size}") }
    .map { it.uppercase() }
    .also { println("Mapped tokens: $it") }
```

## 3. Gotchas

+ **`?.` does the null check, not `let`.** `x.let { }` without `?.` runs even when `x` is `null`.
+ **`x?.let { ... } ?: fallback`** also runs the fallback when the lambda returns `null`
  (see [kotlin_null_safety.md](kotlin_null_safety.md#2-gotchas)).
+ **`return` leaves the enclosing function**, not only the lambda, because scope functions are `inline`.
  To leave only the lambda, use a label: `return@let`.
+ **Nesting** hides the outer `this` or `it`. Avoid it, or use a named parameter or a label such as `this@MainActivity`.
+ In an `apply` or `run` block, a local variable or parameter wins over a member with the same name.
  Write `this.url = url` to set the property.

## Related notes

+ [kotlin_null_safety.md](kotlin_null_safety.md): `?.` and `?:`
+ [kotlin_extension_functions.md](kotlin_extension_functions.md#4-function-types-with-receiver): lambdas with receiver,
  which is how `apply`, `run` and `with` make the object `this`

## Reference

+ [Scope functions (Kotlin docs)](https://kotlinlang.org/docs/scope-functions.html)
+ [Returns and jumps (Kotlin docs)](https://kotlinlang.org/docs/returns.html)
