## Python 3+ RC

In CPython implementation, a python object has two parts:
   * `PyObject` struct
   * `Head` struct.

Pointers:

* `PyObject` has data details. 
* `Head` has pointers to internal functions like get, set, append(relevant to object) and GC information for garbage collection. 
* In Linux there is a concept called `Copy on Write(CoW)`.
* Whenever a Child process writes to a memory of parent. 
* Child process gets a copy of that. So the overall memory increases. 
* For read operations child process can share resources. Not program stack.
* Issue: Drastic reduction of shared memory when forking was done.
* In python there is an issue: __GC updates the head of a python object whenever we assign it. When we create a simple child process from parent. GC updates the head of all objects and CoW happens but in theory we are reading it. Forking the child processes is increasing the memory drastically.__

* So, Instagram tried to disable GC by `gc.disable()` or `gc.set_threshold(0)`.
* Memory requirement decreased but cost was garbage cleanup(cyclic references). Reference counter cleanup is still active we can’t disable it. 

* __Best solution was chosen to do a 
`gc.freeze()` before fork(for master) enable it later. This will not create CoW as gc won’t update object head.__

* __Improvements in shared memory was seen.__