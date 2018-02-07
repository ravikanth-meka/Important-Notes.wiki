### Basics:
### Thread 
 A thread is a thread of execution in a program. <br>
 JVM allows an application to have multiple threads of execution running concurrently.<br>

There are three ways to create a new thread of execution. <br>
1) One is to declare a class to be a subclass of Thread. This subclass should override the run method of class Thread. 
   An instance of the subclass can then be allocated and started.<br>
        
       Thread is in package - java.lang<br>
       public class Thread extends Object implements Runnable<br>
   
2) The other way to create a thread is to declare a class that implements the Runnable interface. <br>
   That class then implements the run method. An instance of the class can then be allocated, passed as an argument when creating Thread, and started. <br>
  
   Runnable is in package - java.lang <br>
      
        @FunctionalInterface 
        public interface Runnable 

3) The Callable interface is similar to Runnable, in that both are designed for classes whose instances are potentially executed by another thread. A Runnable, however, does not return a result and cannot throw a checked exception. <br>

   Callable is part of package - java.util.concurrent <br>
        @FunctionalInterface 
        public interface Callable<V> 
   
    ### Example of creation of Thread: 

        class PrimeThread extends Thread { 
         long minPrime; 
         PrimeThread(long minPrime) { 
             this.minPrime = minPrime; 
         } <br>

         public void run() {<br>
             // compute primes larger than minPrime <br>
              . . . <br>
         } <br>
        } <br>
     
        class MainThread{ <br>
         public static void main(String[] args) <br>
         { <br>
          PrimeThread p = new PrimeThread(143); <br>
          p.start(); <br>
         } <br>
       } <br>

 ### Example of creation of Thread using Runnable: <br>

        class PrimeRun implements Runnable { <br>
         long minPrime; <br>
         PrimeRun(long minPrime) { <br>
             this.minPrime = minPrime; <br>
         } <br>

         public void run() { <br>
             // compute primes larger than minPrime <br>
              . . . <br>
         } <br>
        }<br>
        class MainThread{ <br>
         public static void main(String[] args) <br>
         {<br>
            PrimeRun p = new PrimeRun(143); <br>
            new Thread(p).start(); <br>
          } <br>
         } <br>
    
###     Example of creation of Thread using Callable: <br>
    
Here is a simple example of Java Callable task that returns the name of thread executing the task after one second. We are using Executor framework to execute task and use Java Future to get the result of the submitted tasks. <br>
    
    class PrimeCallable implements Callable { <br>
         long minPrime; <br>
         PrimeRun(long minPrime) { <br>
             this.minPrime = minPrime; <br>
         } <br>

         @Override<br>
         public String call() throws Exception { <br>
              Thread.sleep(1000); <br>
              //return the thread name executing this callable task <br>
              return Thread.currentThread().getName(); <br>
         } <br>
     }  <br>
    
    public class MyCallable  { <br>
    public static void main(String args[]){ <br>
        ExecutorService executor = Executors.newFixedThreadPool(10);<br>
        Callable<String> callable = new MyCallable();<br>
        Future<String> future = executor.submit(callable);<br>
        System.out.println(new Date()+ "::"+future.get());<br>
    }<br>
    }<br>