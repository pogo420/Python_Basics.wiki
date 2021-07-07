# Concurrency, Parallel and Asynchronous
* Concurrency and parallel are not same.
* Concurrency means, multiple tasks start and stop in multiple interleaved time.
* Parallel means, executing multiple tasks simultaneously.
* Asynchronous means, Only non blocking: Avoids blocking CPU when not in use.
* Thread and process pools are used to achieve concurrency.

# GIL and MT
* Global interpreter lock, is a mutex to thread synchronisation. Its used by python interpreter.
* Whenever a task need to access `python runtime`, that particular task have to acquire GIL lock in interpreter.
* GIL will be realised when the task is complete/cancelled or for IO or `when python runtime is not used`.
* GIL will be acquired again before going on to execute further Python code.
* Summary: **Per interpreter ONLY ONE thread can acquire GIL, when the thread is using python runtime.**
* If we are working with multi thread(MT) application, if all the threads are IO extensive, GIL won't be a critical issue.
* Performance will deteriorate when threads are CPU heavy.
* We can easily use thread pool api(concurrent.futures) for IO intensive multiple tasks.
* MT is dependent on OS implementation.

# MP
* Multiprocess is beyond GIL, multi process will fork multiple process -> interpreter.
* We can use process pool api(concurrent.future) for CPU intensive tasks.
* Down side is, process are memory heavy.
* MP is dependent on the limitation of CPU cores and OS.