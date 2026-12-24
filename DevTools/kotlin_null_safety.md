# Kotlin null safety: `?.` and the Elvis operator `?:`

In Kotlin, `String` can't hold `null`, but `String?` can. Two operators do most of the work with nullable types:

+ **Safe call `a?.b`**: `null` if `a` is `null`, otherwise `a.b`.
+ **Elvis operator `a ?: b`**: `a` if it isn't `null`, otherwise `b`. The name comes from `?:` looking like
  Elvis Presley's eyes and hairstyle when turned sideways.

```kotlin
val displayName = nickname ?: "Guest"
```

The left side is evaluated once, and the right side only if the left side is `null`.

## 1. Choosing the right-hand side

| Right-hand side of `?:` | Use it when | Type of the whole expression |
| --- | --- | --- |
| Default value (`"Guest"`, `0`, `emptyList()`) | A sensible default exists | Common supertype of both sides |
| `return ...` | A missing value is normal and there is nothing to do | Non-null type of the left side |
| `throw ...` | A missing value is an error | Non-null type of the left side |

`return` and `throw` can stand there because they are expressions of type `Nothing`, which is a subtype of every type.

### 1.1 Default value

`?.` gives `null` if any step of the chain is `null`, and one `?:` at the end handles all of them:

```kotlin
data class Address(val city: String?)
data class User(val name: String, val address: Address?)

fun cityOf(user: User?): String = user?.address?.city ?: "Unknown"
```

### 1.2 Early exit with `return`

```kotlin
data class Order(val id: String, val customerEmail: String?)

fun sendReceipt(order: Order?): Boolean {
    val safeOrder = order ?: return false
    val email = safeOrder.customerEmail ?: return false   // email is String, not String?

    println("Sending receipt for ${safeOrder.id} to $email")
    return true
}
```

### 1.3 Fail with `throw`

```kotlin
class ConfigException(message: String) : RuntimeException(message)

data class DatabaseConfig(val host: String?, val port: Int?)

fun connect(config: DatabaseConfig?) {
    val cfg = config ?: throw ConfigException("Database configuration is missing")
    val host = cfg.host ?: throw ConfigException("Database host is required")
    val port = cfg.port ?: throw ConfigException("Database port is required")

    println("Connecting to $host:$port")
}
```

When a standard exception is enough, the library functions are shorter:

+ `requireNotNull(x) { "message" }` throws `IllegalArgumentException` (bad argument).
+ `checkNotNull(x) { "message" }` throws `IllegalStateException` (bad state).
+ `x!!` throws `NullPointerException` without a message of your own. Avoid it where one of the others fits.

### 1.4 Mixing them

```kotlin
data class Profile(val bio: String?)
data class Account(val id: Int, val profile: Profile?)

fun printBioSummary(account: Account?) {
    val active = account ?: return                       // no account: nothing to do
    val bio = active.profile?.bio                        // no bio: an error
        ?: throw IllegalStateException("Account ${active.id} has no profile bio")

    println(bio.take(80))
}
```

## 2. Gotchas

+ **Only `null` triggers the fallback.** `0`, `false` and `""` are kept.
  For empty strings use `s.ifEmpty { "Guest" }`, or `if (s.isNullOrBlank()) "Guest" else s` when `s` is nullable.
+ **Precedence**: `?:` binds weaker than arithmetic but stronger than comparison.
  `count ?: 0 + 1` means `count ?: (0 + 1)`, so write `(count ?: 0) + 1`.
+ **`x?.let { ... } ?: fallback` is not an if/else.** The fallback also runs when `x` is non-null but the lambda returns `null`.
  Use `if (x != null) ... else ...` when that matters.

## 3. The same idea in other languages

| Operator | Languages | Falls back when the left side is | Keeps `0` and `""` |
| --- | --- | --- | --- |
| `?:` | Kotlin | `null` | Yes |
| `?:` | Groovy | false by "Groovy truth" (`null`, `false`, `0`, empty string or collection) | No |
| `?:` | PHP | falsy (`null`, `false`, `0`, `""`, `"0"`, `[]`) | No |
| `?:` | GNU C/C++ extension | zero or a null pointer | Not `0`; `""` is a non-null pointer, so it is kept |
| `??` | JavaScript/TypeScript | `null` or `undefined` | Yes |
| `??` | C#, Swift, Dart, PHP | `null` (`nil` in Swift; also an undefined variable or key in PHP) | Yes |

In GNU C, `x ?: y` is `x ? x : y` with `x` evaluated only once. It isn't standard C or C++:

```c
int val = compute_value() ?: default_value;
```

## Related notes

+ [kotlin_lambdas.md](kotlin_lambdas.md): lambda syntax, `it` and `this`
+ [kotlin_scope_functions.md](kotlin_scope_functions.md): `?.let { }` and the other scope functions
+ [kotlin_extension_functions.md](kotlin_extension_functions.md): extensions on nullable receivers
+ [../Android/App/Groovy_intro.md](../Android/App/Groovy_intro.md): `?.`, `?:` and Groovy truth

## Reference

+ [Null safety (Kotlin docs)](https://kotlinlang.org/docs/null-safety.html)
+ [Conditionals with omitted operands (GCC docs)](https://gcc.gnu.org/onlinedocs/gcc/Conditionals.html)
