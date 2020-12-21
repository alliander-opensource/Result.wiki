This page documents the `Result<Error, Value>` API.

## `withDefault(defaultValue: Value): Value`

    fun withDefault(defaultValue: Value): Value {
        return withDefault { defaultValue }
    }

## `withDefault(producer: (Error) -> Value): Value`

    fun withDefault(producer: (Error) -> Value): Value {
        return when (this) {
            is Success -> data
            is Failure -> producer(error)
        }
    }

## `orThrowException(exceptionProducer: (Error) -> Exception): Value`

    fun orThrowException(exceptionProducer: (Error) -> Exception): Value {
        return when (this) {
            is Success -> data
            is Failure -> throw exceptionProducer(error)
        }
    }

## `andThen(transform: (Value) -> Result<Error, T>): Result<Error, T>`

    fun <T> andThen(transform: (Value) -> Result<Error, T>): Result<Error, T> {
        return when (this) {
            is Success -> transform(data)
            is Failure -> Failure(error)
        }
    }

## `map(transform: (Value) -> T)`

    fun <T> map(transform: (Value) -> T): Result<Error, T> {
        return when (this) {
            is Success -> Success(transform(data))
            is Failure -> Failure(error)
        }
    }

## `mapError(transform: (Error) -> T): Result<T, Value>`

    fun <T> mapError(transform: (Error) -> T): Result<T, Value> {
        return when (this) {
            is Success -> Success(data)
            is Failure -> Failure(transform(error))
        }
    }

## `use(actOn: (Value) -> Unit): Result<Error, Value>`

    fun use(actOn: (Value) -> Unit): Result<Error, Value> {
        when (this) {
            is Success -> actOn(data)
            is Failure -> Unit
        }
        return this
    }

## `useError`(actOn: (Error) -> Unit): Result<Error, Value>`

    fun useError(actOn: (Error) -> Unit): Result<Error, Value> {
        when (this) {
            is Success -> Unit
            is Failure -> actOn(error)
        }
        return this
    }
