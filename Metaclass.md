Pointers
* Even class(in python) is an object of type `type`.
* Every class is an object of a special class, called `metaclass`.
* type is default and builtin `metaclass`.
* To create custom `metaclass`, we need to create a subclass of `type`.
* override any one or both of `__new__` or `__init__`.
* to change the metaclass behavior of a class, 
```
class ClassName(metaclass=CustomMetaclass):
     
    def __new__(cls, *args, **kargs):
        obj = super().__new__(cls, *args, **kargs)
        return obj
```
* Metaclass is powerful than decorator when we change the behavior of class/do code injection.
* Reason: __All the class inheriting above class will have its meta class updated.__
* Perfect for applying logic to all the methods in a class, and its sub-classes.
