This page documents the `Result<Error, Value>` API. The API is grouped into sections according usages.

## Unwrapping
Sometimes it is necessary to unwrap a result into an actual value. For example, calling an external library that is unaware of `Result<Error, Value>`. Because a result could be a failure one should either provide a default value or, when that is impossible, throw an exception.

### `withDefault(defaultValue: Value): Value`


#### Definition

    fun withDefault(defaultValue: Value): Value {
        return withDefault { defaultValue }
    }

### `withDefault(producer: (Error) -> Value): Value`


#### Definition

    fun withDefault(producer: (Error) -> Value): Value {
        return when (this) {
            is Success -> data
            is Failure -> producer(error)
        }
    }

### `orThrowException(exceptionProducer: (Error) -> Exception): Value`

#### Definition

    fun orThrowException(exceptionProducer: (Error) -> Exception): Value {
        return when (this) {
            is Success -> data
            is Failure -> throw exceptionProducer(error)
        }
    }

## Chaining
The preferred style of working with `Result<Error, Value>` is the produce it early in the computation chain, keeping it throughout and use the methods for unwrapping at the end of the computation chain. The following methods help in achieving that goal.

### `map(transform: (Value) -> T)`

#### Definition

    fun <T> map(transform: (Value) -> T): Result<Error, T> {
        return when (this) {
            is Success -> Success(transform(data))
            is Failure -> Failure(error)
        }
    }

### `mapError(transform: (Error) -> T): Result<T, Value>`

#### Definition

    fun <T> mapError(transform: (Error) -> T): Result<T, Value> {
        return when (this) {
            is Success -> Success(data)
            is Failure -> Failure(transform(error))
        }
    }

### `andThen(transform: (Value) -> Result<Error, T>): Result<Error, T>`

#### Definition

    fun <T> andThen(transform: (Value) -> Result<Error, T>): Result<Error, T> {
        return when (this) {
            is Success -> transform(data)
            is Failure -> Failure(error)
        }
    }

## Using
There comes a moment in a chain of computation that you want to use the result without unwrapping the value. For example, when one wants to log various details of the computation chain.

### `use(actOn: (Value) -> Unit): Result<Error, Value>`

#### Definition

    fun use(actOn: (Value) -> Unit): Result<Error, Value> {
        when (this) {
            is Success -> actOn(data)
            is Failure -> Unit
        }
        return this
    }

### `useError`(actOn: (Error) -> Unit): Result<Error, Value>`

#### Definition

    fun useError(actOn: (Error) -> Unit): Result<Error, Value> {
        when (this) {
            is Success -> Unit
            is Failure -> actOn(error)
        }
        return this
    }
