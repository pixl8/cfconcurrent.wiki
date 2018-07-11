# A Full ExecutorService Example

Let's look at a full example. This will include:

1. Creating an ExecutorService in Application.cfc, along with ensuring it is correctly shut down
1. Submitting tasks to the executor service for concurrent execution
1. Retrieving results of task execution

Note that **this is just the beginning**, but it demonstrates most of the moving parts.

## Application.cfc

```coldfusion
component {

	this.name = "MyApp";

	function onApplicationStart(){
		//a maxConcurrent of 0 will cause the service to default to the number of Available Processors + 1
		application.executorService = createObject("component", "cfconcurrent.ExecutorService")
			.init( serviceName = "executorServiceExample", maxConcurrent = 0, maxWorkQueueSize = 100000);
		application.executorService.setLoggingEnabled( true );
		application.executorService.start();
	}

	function onRequestStart(){
		if( structKeyExists(url, "reinit") and url.reinit eq "hotdawg" ){
			applicationStop();
			onApplicationStop();
		}
	}

	function onApplicationStop(){
		application.executorService.stop();
	}

}
```

This creates an `ExecutorService` whose maxConcurrent processes depends on available processors. **NOTE**: `onApplicationStop` stops the service. **This is important**. Always stop what you start.

## ATask.cfc

[[Tasks]] are the central unit of work. They are the answer to the question, "Who does the work around here?". Often, tasks will delegate their processing to other objects and will simply act as wrappers for use when concurrency is required. Tasks implement a `call()` method and return results that are useful to you. The executorService will invoke your `call()` method. Here's an example:

```coldfusion
component{
	results = { created = now(), createTS = getTickCount(), error={} };

	function init( id ){
		structAppend( results, arguments );
		return this;
	}

	function call(){
		try{
			results.message = "Hidey ho!";
		} catch( any e ){
			writeLog("OH NOES!!!!! #e.message#; #e.detail#");
			results.error = e;
		}
		results.endTS = getTickCount();
		return results;
	}
}
```

Note that this CFC looks like any other... you initialize it with data and objects that are meaningful to it. The `call()` method does the work and returns a result.

## Submit Tasks to the Executor

You have an executor configured. You have a Task that "does stuff". Now, you want to run many instances of those tasks concurrently

You have two choices: Submit and ignore the result, or Submit and wait for the result. ( If you use a [[ExecutorCompletionService]] you have a powerful third choice ). 

Submit and ignore result -- or fire-and-forget -- looks like this:

```coldfusion
task = new HelloTask( "myID" );
future = application.executorService.submit( task );
```

Submit and wait for result looks like this:

```coldfusion
task = new HelloTask( "myID" );
future = application.executorService.submit( task );
result = future.get();
```

`future.get()` will return the result of the `call()` method above. You also have the option of setting a timeout on that get() method, such that if it doesn't return in a specified amount of time it cancels execution and returns an exception.

## Next Steps

In addition to submitting single tasks for execution, you can submit groups of tasks. This is akin to the typical thread.start(); thread.join() idiom, wherein you have a group of work that needs to be done concurrently and then the results of that group processed as a whole. See `invokeAll()` in [[ExecutorService]].

Often, you do not want to immediately wait for the results of a task, but you do want to process them eventually. Look at [[ExecutorCompletionService]].

Finally, when you need **heartbeat** style tasks -- which run every so many seconds (or milliseconds, or minutes) -- look at [[ScheduledThreadPoolExecutor]].



