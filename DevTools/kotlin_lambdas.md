# Kotlin lambdas: syntax, `it` and `this`

A **lambda** is an unnamed function written as `{ parameters -> body }` and used as a value:
stored in a variable, passed to a function, or returned from one.

## 1. Syntax

```kotlin
val sum: (Int, Int) -> Int = { a, b -> a + b }    // parameter types come from the declared type
val multiply = { x: Int, y: Int -> x * y }        // or are written in the lambda

val result = sum(3, 4)   // 7
```

+ **Result**: the value of the last expression, without `return`. If the expected type returns `Unit`, that value is ignored.
+ **One parameter**: its declaration can be omitted if the compiler knows its type; it is then called `it`.
+ **Trailing lambda**: if the last argument is a lambda, it goes outside the parentheses.
  If it is the only argument, the parentheses can be dropped.
+ **Unused parameter**: name it `_`, e.g. `map.forEach { (_, value) -> println(value) }`.

```kotlin
val numbers = listOf(1, 2, 3, 4, 5)

val evens = numbers.filter { it % 2 == 0 }
val labels = numbers.map { num -> "Item #$num" }
```

## 2. Function types and higher-order functions

A function type is written `(A, B) -> R`, or `() -> Unit` with no parameters and no useful result.
A **higher-order function** takes or returns a function:

```kotlin
fun applyOperation(x: Int, y: Int, operation: (Int, Int) -> Int): Int = operation(x, y)

val added = applyOperation(10, 5) { a, b -> a + b }   // 15
val larger = applyOperation(10, 5, ::maxOf)           // 10: reference to an existing function
```

A lambda can also stand in for a Java interface with a single abstract method, or a Kotlin `fun interface` (**SAM conversion**).
That is why Android listeners can be written as lambdas:

```kotlin
button.setOnClickListener { view -> view.isEnabled = false }   // View.OnClickListener
```

## 3. Capturing variables

A lambda can read and also **modify** local variables of the enclosing function.
(A Java lambda can only read them, and they must be effectively final.)

```kotlin
fun makeCounter(): () -> Int {
    var count = 0
    return {
        count += 1
        count
    }
}

val counter = makeCounter()
println(counter())   // 1
println(counter())   // 2
```

On Android, a lambda that uses a member of an activity or view captures that object.
If a long-lived object keeps the lambda, the activity leaks, so unregister callbacks.

## 4. `it` and `this`

`it` is a **parameter**; `this` is a **receiver**. The function type decides which one a lambda gets:

| | `it` | `this` |
| --- | --- | --- |
| Function type | `(T) -> R` | `T.() -> R` (lambda with receiver) |
| Examples | `map`, `filter`, `let`, `also` | `apply`, `run`, `with`, `buildString` |
| Member access | `it.name` | `name` or `this.name` |
| Renaming | `{ user -> ... }` | Not possible; an outer `this` is reached with a label |
| Meaning of `this` inside | Unchanged: the enclosing class or receiver, if any | The receiver |

### 4.1 Lambda with receiver

```kotlin
fun buildWithPrefix(prefix: String, block: StringBuilder.() -> Unit): String {
    val sb = StringBuilder(prefix)
    sb.block()                      // inside block, `this` is sb
    return sb.toString()
}

val greeting = buildWithPrefix("Hello, ") {
    append("Kotlin ")               // same as this.append(...)
    append("lambdas!")
}
```

### 4.2 Nested lambdas

+ **Nested `it`**: the inner `it` hides the outer one, so name at least one of them.

```kotlin
val rows = listOf(listOf(1, 2), listOf(3, 4))
val doubled = rows.map { row -> row.map { it * 2 } }
```

+ **Nested `this`**: a plain `this` is the innermost receiver. `this@ClassName` is the instance of an enclosing class,
  and `this@functionName` is the receiver of the lambda passed to that function (e.g. `this@apply`).

```kotlin
class MainActivity : Activity() {
    private fun openDetail() {
        val intent = Intent(this, DetailActivity::class.java).apply {
            // here `this` is the Intent
            putExtra("caller", this@MainActivity.localClassName)
        }
        startActivity(intent)
    }
}
```

## 5. `return` in lambdas and anonymous functions

An **anonymous function** is a function without a name: `fun(x: Int): Int { return x * 2 }`.
Unlike in a lambda, `return` there leaves only the anonymous function.

| | Lambda | Anonymous function |
| --- | --- | --- |
| Result | Last expression | `return value`, or an expression body (`fun(x: Int) = x * 2`) |
| Plain `return` | Leaves the enclosing function; allowed only if the lambda is inlined (`forEach`, `let`, ...) | Leaves the anonymous function |
| Leaving only the lambda early | `return@label` | Plain `return` |
| Declaring the return type | Not possible in the lambda itself | Possible |
| `it` | Yes | No |

```kotlin
fun printPositive(values: List<Int>) {
    values.forEach {
        if (it <= 0) return@forEach   // skip this element; a plain `return` would leave printPositive()
        println(it)
    }
}
```

## Related notes

+ [kotlin_scope_functions.md](kotlin_scope_functions.md): choosing between `let`, `run`, `with`, `apply` and `also`
+ [kotlin_extension_functions.md](kotlin_extension_functions.md): receivers in extension functions
+ [kotlin_null_safety.md](kotlin_null_safety.md): `?.let { }` and `?:`
+ [../Android/App/Groovy_kotlin_DSL.md](../Android/App/Groovy_kotlin_DSL.md): Gradle Kotlin DSL, built on lambdas with receivers

## Reference

+ [Higher-order functions and lambdas (Kotlin docs)](https://kotlinlang.org/docs/lambdas.html)
+ [This expressions (Kotlin docs)](https://kotlinlang.org/docs/this-expressions.html)
+ [Returns and jumps (Kotlin docs)](https://kotlinlang.org/docs/returns.html)
+ [Functional (SAM) interfaces (Kotlin docs)](https://kotlinlang.org/docs/fun-interfaces.html)
