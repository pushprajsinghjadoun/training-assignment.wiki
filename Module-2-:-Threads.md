# Threads

## Creating Threads and starting.

A thread is a unit of execution within a process. It allows for concurrent execution of two or more parts of a program. In Java, creating a new **thread** is achieved by extending the Thread class or implementing the **Runnable** interface. The steps to create and start a new thread are as follows:

    1. Create a new class that extends **Thread** or implements **Runnable**.
    2. Override the **run()** method to specify the code that should be executed when the thread is started.
   3. Create a new instance of the class.
    4. Call the **start()** method on the instance to start the thread.

Example:

```
class MyThread extends Thread {
    public void run() {
        // code to be executed in this thread
    }
}

MyThread thread = new MyThread();
thread.start();

```
Alternatively, the same can be achieved by implementing the Runnable interface and passing it to a Thread constructor:

```
class MyRunnable implements Runnable {
    public void run() {
        // code to be executed in this thread
    }
}

Thread thread = new Thread(new MyRunnable());
thread.start();

```

## Thread States

A thread can be in one of several states at any given time. The Thread class defines the following states:

    1. **New:** The thread is in this state before it has been started.
    2. **Runnable:** The thread is in this state when it is executing or waiting to execute on the CPU.
    3.** Blocked:** The thread is in this state when it is waiting for a monitor lock to be released.
    4. **Waiting:** The thread is in this state when it is waiting indefinitely for another thread to perform a specific action.
    5. **Timed Waiting:** The thread is in this state when it is waiting for a specific amount of time for another thread to perform a specific action.
    6. **Terminated:** The thread is in this state when it has completed its execution or has been stopped.


## Sleep, Notify, NotifyAll, Yield, Join methods

Java provides several methods to control the execution of threads. The most commonly used methods are sleep(), notify(), notifyAll(), yield(), and join().

* **sleep()**

The sleep() method is used to pause the execution of a thread for a specified amount of time. The syntax for the sleep() method is:

```
Thread.sleep(long milliseconds);

```


Example 

```
try {
    Thread.sleep(1000); // sleep for 1 second
} catch (InterruptedException e) {
    e.printStackTrace();
}

```

* **notify() and notifyAll()**

The notify() and notifyAll() methods are used to wake up one or all threads that are waiting on a monitor lock. The notify() method wakes up one thread, and the notifyAll() method wakes up all threads. The syntax for the notify() and notifyAll() methods are:

```
object.notify();
object.notifyAll();

```
Example

```
synchronized (object) {
    object.notify(); // wake up one thread waiting on this object
}

```

* **yield()**

The yield() method is used to pause the execution of a thread to give other threads a chance to run. The syntax for the yield() method is:

```
Thread.yield();

```

Example

```
Thread.yield(); // pause execution and give other threads a chance to run

```


* **join()**

The join() method is used to wait for a thread to complete its execution before continuing with the current thread. The syntax for the join() method is:

```
thread.join();
```

Example:

```
Thread thread = new Thread(new MyRunnable());
thread.start();

try {
    thread.join(); // wait for thread to complete
} catch (InterruptedException e) {
    e.printStackTrace();
}

```
In this example, the current thread waits for the thread to complete its execution by calling the join() method on it. Once the thread completes, the current thread can continue with its own execution.



## Synchronization

Synchronization is the process of coordinating the execution of multiple threads to ensure that they don't access shared resources simultaneously. In Java, synchronization is achieved using the synchronized keyword. When a method or block of code is marked as synchronized, only one thread can execute it at a time.

```
public synchronized void incrementCounter() {
    counter++;
}

```

In this example, the incrementCounter() method is marked as synchronized. This means that only one thread can execute this method at a time, ensuring that the counter variable is incremented correctly.


## Locks

In addition to using the synchronized keyword, Java also provides explicit locks to achieve synchronization. Locks can be useful in situations where more fine-grained control is required over synchronization.

```
Lock lock = new ReentrantLock();

public void incrementCounter() {
    lock.lock();
    try {
        counter++;
    } finally {
        lock.unlock();
    }
}

```

In this example, a ReentrantLock object is created and used to synchronize the access to the counter variable. The lock() method is called to acquire the lock before accessing the counter variable, and the unlock() method is called to release the lock after the access is complete.


## Thread Interaction

Threads can interact with each other in several ways, such as waiting for other threads to finish, notifying other threads of events, and exchanging data between threads.


* **wait() and notify()**

The wait() and notify() methods can be used to coordinate the execution of multiple threads. When a thread calls the wait() method, it waits for another thread to call the notify() method on the same object. The notify() method wakes up one of the waiting threads.


```
public synchronized void waitForSignal() throws InterruptedException {
    while (!signal) {
        wait();
    }
    // clear signal and continue running.
    signal = false;
}

public synchronized void setSignal() {
    signal = true;
    notify();
}

```

In this example, the waitForSignal() method waits for the signal variable to be set to true. If it's not true, the method calls the wait() method, which causes the thread to block until another thread calls the notify() method. The setSignal() method sets the signal variable to true and calls the notify() method to wake up one of the waiting threads.

* **join()**

The join() method can be used to wait for a thread to finish its execution before continuing with the current thread.


```
Thread t1 = new Thread(new MyRunnable());
Thread t2 = new Thread(new MyRunnable());

t1.start();
t2.start();

t1.join();
t2.join();

System.out.println("All threads have finished executing.");

```

In this example, two threads are created and started. The join() method is called on both threads to wait for them to finish executing before printing the final message.


* **inter-thread communication**

Threads can communicate with each other by sharing data through shared objects. Synchronization is required to ensure that the shared data is accessed in a thread-safe manner.


```
class SharedObject {
    private int value;

    public synchronized void setValue(int value) {
        this.value = value;
        notifyAll();
    }

    public synchronized int getValue() throws InterruptedException {
        while (value == 0) {
            wait();
        }
        return value;
    }
}

```

In this example, the SharedObject class has two methods that access the value variable. The setValue() method sets the value variable and calls the notifyAll() method to wake up all the waiting threads. The getValue() method waits for the value variable to be set to a non-zero value using the wait() method, and then returns the value. This ensures that the getValue() method only returns a non-zero value when it's available, and it waits for the value to be set if it's not yet available.



