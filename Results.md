# Results
`Result<T>` is a type that is used to prevent the program from throwing an exception.
It wraps around a value of type `T` or an `Exception`. 

## Getting Value
There are multiple ways to get the value out of a `Result`.

### Get value or throw.
**THIS METHOD SHOULD BE USED WITH CAUTION!**
The reason to use Results is to prevent exception from being thrown, using this method ignores this purpose!

The easiest way to get the value is the method `GetValueOrThrow`.
How you can tell by the name. 
If the result was successful, you get the value. If not, the wrapped exception is thrown.

```cs
var value = result.GetValueOrThrow();
```

### Try get value
This is the recommended way to get the value. Ideally you can return the [`ErrorResult`](#ErrorResult), if this method fails.

```cs
if(!result.TryGetValue(out var value)){
    return;
}

// use the value here.
```
## Getting Value
### Try get error
This is the recommended way to get the error.

```cs
if(result.TryGetError(out Exception error)){
    Console.WriteLine(error.Message);
}
```

## ErrorResult
The `Result<T>` is a generic type. If you know you have an error and just want to return that, you can't do that, if `T` is different.
That's why the `Result<T>` type has the `TryToErrorResult` method.

The ErrorResult is a universal type, that can get parsed implicit into any other Result type. 

```cs
private Result<int> Example(){
    Result<bool> result = ResultMethod();
    if(!result.Success && result.TryToErrorResult(out var errorResult){
           return errorResult;
    }

    // ...
}
```

You can see that the error can be returned even though the inner Result is `Result<bool>` and the outer `Result<int>`.


## Use Results your self

### Successful result
You return a successful result with `Result.Ok(value)`.
```cs
public Result<int> Example(){
    return Result.Ok(1)
}
```

#### Empty success result
Sometimes you don't need to return a value but want to return a specific error, if it fails. For that you can use Result<SuccessResponse>.

```cs
public Result<SuccessResponse> Example(){
    return Result.Ok();
}
```

### Error result
You return an error result with `Result.Error(error)`. The `error` can be either an exception or a string. The string is converted to a `TextException`.

#### Exception
```cs
public Result<SuccessResponse> Example(int value){
    if(value < 0){
        var exception = new ArgumentException("The value must be at least 0");
        return Result.Error(exception);
    }

    // ...
}
```

#### String
```cs
public Result<SuccessResponse> Example(int value){
    if(value < 0){
        return Result.Error("The value must be at least 0");
    }

    // ...
}
```