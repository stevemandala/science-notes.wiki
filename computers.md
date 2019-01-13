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

Locks as atomic shared resource protection
Semaphore as a generalized lock
Monitor as a dependency lock 

Event base vs Threat manager?

