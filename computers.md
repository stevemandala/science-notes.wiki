Operating Systems

Threads

Starting threads
Internals: See ThreatRoot()

Switching: See yield(), join()

Stopping threads:
Internals: See ThreadFinish()

Kernel vs User-mode Threading: 
* Several user-mode threads running in a single kernel thread
* Kernel mode threading: expensive, multiplexes across all threads and better supports interrupts and I/O(?); 
* User-mode: cheaper, custom scheduling, supports yield() only

Event-based programming as an alternative to threads
Non-blocking?


Event base vs Threat manager?

Synchronization
Atomic Operations
Loads and Stores
Locks
Busy-waiting
Atomic instruction sequences
Priority inversion


Locks as atomic shared resource protection
Semaphore as a generalized lock
Mutex (Binary Semaphore)
Scheduling constraints (e.g. dependencies)
Monitor as a dependency lock 
Use: Producers-Consumers

Conditional variable
