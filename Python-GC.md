
Two approach is followed in python
* Reference counting 
* Generational garbage collection

RC:
* Whenever we assign a name to an object. 
* Reference count of the object increases. 
* When we del a name: reference count of object decreases. 
* When reference count of object = 0.
* It is garbage collected.

Limitations:
* There is limitation of reference counting, it can not resolve cyclic references. 
* Even if we do del operations on object with cyclic reference, it might be no longer accessible in code but it’s exists in memory. Reason: reference count is not zero. 
* To fix this python 3 uses generational garbage collection. 

In generational garbage collection we have two concept 
* Generations 
* Threshold

Generational Notes:
* There are 3 generations available. 
* If an object survives first generation it’s moved to next. 
* When we say survives we mean survives garbage collection.
* Every generation has threshold. 
* When that threshold is crossed garbage collection is triggered. Threshold is on max allocation - de allocation.

Quick pointers:
* We cannot disable reference counting.
* We can disable generational garbage collection 
* We can view and modify threshold.
* Memory release are added to python private heap no given to os.