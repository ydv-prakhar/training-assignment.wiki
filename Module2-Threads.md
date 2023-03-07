# **Threads in Java**
Threads are the smallest units of execution within a process. They allow concurrent execution of multiple tasks within a single process. Threads are independent, but they share the same memory space, which makes communication between threads much faster than between different processes. In this article, we will cover the different aspects of Threads, including creating threads, thread states, synchronization, locks, and thread interaction.

## **Creating Threads and Starting**

In Java, we can create threads by implementing the Runnable interface or by extending the Thread class. Here is an example of creating a thread by implementing the Runnable interface:


>` public class MyRunnable implements Runnable {`

>`     public void run() {`

>`         // code to be executed in this thread`

>`     }`

>` }`


>` public static void main(String[] args) {`

>`     MyRunnable myRunnable = new MyRunnable();`

>`     Thread thread = new Thread(myRunnable);`

>`     thread.start();`

>` }`


In this example, we create a new class called MyRunnable that implements the Runnable interface. We override the run() method, which contains the code to be executed in this thread. In the main() method, we create a new instance of MyRunnable, then we create a new Thread object and pass the instance of MyRunnable to it. Finally, we call the start() method of the Thread object to start the new thread.

## **Thread States**

A thread can be in one of the following states:

* **NEW**: The thread has been created, but it has not started yet.
* **RUNNABLE**: The thread is executing, or it is ready to execute.
* **BLOCKED**: The thread is blocked waiting for a lock to be released.
* **WAITING**: The thread is waiting for another thread to perform a specific action.
* **TIMED_WAITING**: The thread is waiting for another thread to perform a specific action for a specified amount of time.
* **TERMINATED**: The thread has finished executing.

## **Sleep, Notify, NotifyAll, Yield, Join Methods**

**`sleep()`**: The sleep() method is used to pause the execution of the current thread for a specified amount of time. Here is an example:

>` try {`

>`     Thread.sleep(1000); // pause for 1 second`

>` } catch (InterruptedException e) {`

>`     // handle exception`

>` }`

**`notify()`**: The notify() method is used to wake up one of the threads that are waiting on the same object. Here is an example:

>` synchronized (myObject) {`

>`     myObject.notify(); // wake up one thread waiting on myObject`

>` }`

**`notifyAll()`**: The notifyAll() method is used to wake up all threads that are waiting on the same object. Here is an example:

>` synchronized (myObject) {`

>`     myObject.notifyAll(); // wake up all threads waiting on myObject`

>` }`

**`yield()`**: The yield() method is used to give up the current thread's CPU time to another thread of the same priority. Here is an example:

>` Thread.yield(); // give up CPU time to another thread`

`**join()**`: The join() method is used to wait for a thread to finish executing before continuing with the current thread. Here is an example:

>` Thread thread = new Thread(myRunnable);`

>` thread.start();`

>` try {`

>`     thread.join(); // wait for thread to finish executing`

>` } catch (InterruptedException e) {`

>`     // handle exception`

>` }`

## **Synchronization**
In a multi-threaded environment, it's common for multiple threads to access shared resources simultaneously. This can lead to data inconsistencies and other issues if not managed correctly. Synchronization is the process of controlling the access of multiple threads to shared resources to avoid such issues.

In Java, synchronization is achieved using the synchronized keyword. We can apply the synchronized keyword to a method or a block of code to ensure that only one thread can execute it at a time. When a thread enters a synchronized block, it acquires the lock associated with the object that the block is synchronized on. Other threads trying to enter the same block will be blocked until the lock is released.

Here's an example of using the synchronized keyword to synchronize a method:


>` class Counter {`

>`     private int count;`

>`     public synchronized void increment() {`

>`         count++;`

>`     }`


>`     public synchronized void decrement() {`

>`         count--;`

>`     }`


>`     public synchronized int getCount() {`

>`         return count;`

>`     }`

>` }`

In the above example, all the methods of the Counter class are synchronized. This ensures that only one thread can access the count variable at a time, preventing data inconsistencies.

## **Locks**
In addition to the synchronized keyword, Java also provides a Lock interface for finer-grained synchronization. A Lock is an object that can be used to manage access to shared resources by multiple threads. A thread can acquire a lock by calling the lock() method on a Lock object and release it by calling the unlock() method.

Using a Lock allows us to control the behavior of the threads that are waiting for the lock. For example, we can specify whether a waiting thread should spin-wait or block, and we can also specify the order in which threads acquire the lock.

Here's an example of using a Lock to synchronize access to a shared resource:


>` class Counter {`

>`     private int count;`

>`     private Lock lock = new ReentrantLock();`


>`     public void increment() {`

>`         lock.lock();`

>`         try {`

>`             count++;`

>`         } finally {`

>`             lock.unlock();`

