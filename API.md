This page documents the `Result<Error, Value>` API. The API is grouped into sections according usages.

To showcase the various usages of the API we pretend to have a request random numbers from an external source. The source of random numbers can be ask for a random number with the following interface.

```kotlin
interface Source {
    fun random(): Result<Problem, Int>
}
```

This signals that requesting a random number from the source returns a value of `Int` but it might fail. The problems that could occur when requesting a random number from our source are:

```kotlin
enum class Problem {
    Connection,
    Timeout,
    Overflow
}
```

When a connection to our source could not be established we signal a `Problem.Connection`. When a request for a random number takes to long we signal a `Problem.Timeout`. Finally, when the source returns an number we can not represent as an integer we signal a `Problem.Overflow`


## Creation
At the start of a computation chain one needs a means of creating a result. To create a result one uses the constructor of the sub-classes 

### `Success<Error, Value>(val data: Value)`
Turn a value into a successful result

#### Example

```kotlin
val result: Result<Problem, Int> = Success(37)
```

#### Definition

```kotlin
data class Success<Error, Value>(val data: Value) : Result<Error, Value>() {
    override fun toString(): String {
        return "Success(data=$data)"
    }
}
```

### `Failure<Error, Value>(val error: Error)`
Turn a problem into a result

#### Example

```kotlin
val result: Result<Problem, Int> = Failure(Problem.Timeout)
```

#### Definition

```kotlin
data class Failure<Error, Value>(val error: Error) : Result<Error, Value>() {
    override fun toString(): String {
        return "Failure(error=$error)"
    }
}
```

## Unwrapping
Sometimes it is necessary to unwrap a result into an actual value. For example, calling an external library that is unaware of `Result<Error, Value>`. Because a result could be a failure one should either provide a default value or, when that is impossible, throw an exception.

### `withDefault(defaultValue: Value): Value`


#### Definition

```kotlin
fun withDefault(defaultValue: Value): Value {
    return withDefault { defaultValue }
}
```

### `withDefault(producer: (Error) -> Value): Value`


#### Definition

```kotlin
fun withDefault(producer: (Error) -> Value): Value {
    return when (this) {
        is Success -> data
        is Failure -> producer(error)
    }
}
```

### `orThrowException(exceptionProducer: (Error) -> Exception): Value`

#### Definition

```kotlin
fun orThrowException(exceptionProducer: (Error) -> Exception): Value {
    return when (this) {
        is Success -> data
        is Failure -> throw exceptionProducer(error)
    }
}
```

## Chaining
The preferred style of working with `Result<Error, Value>` is the produce it early in the computation chain, keeping it throughout and use the methods for unwrapping at the end of the computation chain. The following methods help in achieving that goal.

### `map(transform: (Value) -> T)`

#### Definition

```kotlin
fun <T> map(transform: (Value) -> T): Result<Error, T> {
    return when (this) {
        is Success -> Success(transform(data))
        is Failure -> Failure(error)
    }
}
```

### `mapError(transform: (Error) -> T): Result<T, Value>`

#### Definition

```kotlin
fun <T> mapError(transform: (Error) -> T): Result<T, Value> {
    return when (this) {
        is Success -> Success(data)
        is Failure -> Failure(transform(error))
    }
}
```

### `andThen(transform: (Value) -> Result<Error, T>): Result<Error, T>`

#### Definition

```kotlin
fun <T> andThen(transform: (Value) -> Result<Error, T>): Result<Error, T> {
    return when (this) {
        is Success -> transform(data)
        is Failure -> Failure(error)
    }
}
```

## Using
There comes a moment in a chain of computation that you want to use the result without unwrapping the value. For example, when one wants to log various details of the computation chain.

### `use(actOn: (Value) -> Unit): Result<Error, Value>`

#### Definition

```kotlin
fun use(actOn: (Value) -> Unit): Result<Error, Value> {
    when (this) {
        is Success -> actOn(data)
        is Failure -> Unit
    }
    return this
}
```

### `useError`(actOn: (Error) -> Unit): Result<Error, Value>`

#### Definition

```kotlin
fun useError(actOn: (Error) -> Unit): Result<Error, Value> {
    when (this) {
        is Success -> Unit
        is Failure -> actOn(error)
    }
    return this
}
```