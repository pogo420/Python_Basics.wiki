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
* Lets assume a class: `ClassDummy` and write down the object creation process 
   * when we write `ClassDummy()`, `__call__()` method of meta class is called, default meta class: `type`
   * `type.__call__()` calls `ClassDummy.__new__()` and if return a object of type ClassDummy or its subclasses `ClassDummy.__init__()` is called.
   * otherwise we need to call initialiser explicitly.
   * `__new__()` is constructor and `__init__()` is initialiser.

