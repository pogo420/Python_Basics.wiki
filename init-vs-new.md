Pointers:
* `__new__` is a class method which is responsible of class instance creation, when we override that we need to return class instance.
* `__init__` is an instance method, its responsible for object initialization.
* When we do ClassName() first `__new__` is called followed by `__init__`.
* Snippets:
```
    def __new__(cls, *args, **kwargs):
        return super().__new__(cls, *args, **kwargs)
```
* We can use __new__ extensively, if we want to control object creation process.
