## What is it?
* It's a design pattern to modify the behavior of an object.
* In Python a decorator can be a `function` or `class`.
* It can be applied on a `class`, `method` and `function`.
* Decorators are builtin into python.

## Function decorators.
* Generic function decorators follows a pattern, let us discuss that.
```
def decorator_function(is_enabled=True):  # top level, for decorator arguments
    def function_wrapper(target_func):  # next level, for function or method or class instance
        def wrapper(*args, **kwargs):  # last level, for function or method or class arguments
            if is_enabled:
                result = target_func(*args, **kwargs)
                return result
            return None
        return wrapper
    return function_wrapper
```
* Use like `@decorator_function()` to use default arguments.
* Example usage:
```
import time


def decorator_function(is_enabled=True):
    def function_wrapper(target_func):
        def wrapper(*args, **kwargs): 
            if is_enabled:
                start = time.time()
                result = target_func(*args, **kwargs)
                print(f"Function took:{time.time()-start} seconds")
                return result
            return None
        return wrapper 
    return function_wrapper


@decorator_function()
def random_function(n: int) -> None:
    for i in range(n):
        time.sleep(0.1)
        print(i)


if __name__ == "__main__":
    random_function(7)
``` 
* Creating a singleton class using decorator.
```
def decorator(class_):  # class object
    instance = {}  # dictionary for {class -> object}

    def inner(*args, **kwargs):  # class constructor arguments
        if not instance.get(class_):  # is instance is not created 
            instance[class_] = class_(*args, **kwargs)  # create an instance 
        return instance[class_]

    return inner


@decorator
class Database:

    def __init__(self, i):
        print("Connecting to DB")


if __name__ == "__main__":
    d1 = Database(1)
    d2 = Database(2)
```

## Class decorators.
* Pattern of class decorator.
```
class _ClassDecorator:
    def __init__(self, function):
        self.function = function  # function or method or class instance

    def __call__(self, *args, **kwargs):  # function/method/class arguments
        # decorator logic under this
        # executed when instances are called as function, x(arg1, arg2, ...) is a shorthand for x.__call__(arg1, arg2, ...
        # x is class instance
        return self.function(*args, **kwargs)
```
* Using with decorator parameters.
```
class _ClassDecorator:
    def __init__(self, function, is_enabled=True):
        self.function = function
        self.is_enabled = is_enabled

    def __call__(self, *args, **kwargs): 
        if self.is_enabled:
            start = time.time()
            result = self.function(*args, **kwargs)
            print(f"Function took:{time.time() - start} seconds")
            return result
        return None


def ClassDecorator(function=None, is_enabled=True):
    if function:
        return _ClassDecorator(function)  # without parameters

    def wrapper(function_):
        return _ClassDecorator(function_, is_enabled)  # with parameters

    return wrapper


@ClassDecorator(is_enabled=True)
def random_function(n: int) -> None:
    for i in range(n):
        time.sleep(0.1)
        print(i)


if __name__ == "__main__":
    random_function(7)
```
