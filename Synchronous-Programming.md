# Overview
It is strongly recommended to use `async` programming practices for better performance and responsive apps. However, some legacy apps cannot use asynchronous programming. 

MSAL dotnet is based on Task based Asynchronous Pattern (TAP). This page provides links to guidance about how to use `async` methods in a synchronous way. This has no one solution that fits all. So various best practices are recommended.

## Asynchronous programming
If you are not familiar with asynchronous programming, this article will get you familiarized with it.
- [Asynchronous programming with `async `and await](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/)

You can check for courses on linkedin:
- [Advanced Programming in C#](https://www.linkedin.com/learning/async-programming-in-c-sharp/introduction?u=3322)

## Calling Asynchronous methods from Synchronous code
There are several ways to run asynchronous code from a synchronous code. Various links are listed here.

- [Task Run Synchronously](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.runsynchronously?view=net-5.0)
- [Waits for task to complete](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.wait?view=net-5.0)
- [Wait to get result](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1.result?view=net-5.0#remarks)

If you need to run multiple tasks at a time prior to wrapping them, it may be useful to take a look at this one.

- [Consuming the Task-based Asynchronous Pattern](https://docs.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/consuming-the-task-based-asynchronous-pattern)

Also, watch out for exceptions and deadlocks.
- [Understanding Async, Avoiding Deadlocks in C#](https://medium.com/rubrikkgroup/understanding-async-avoiding-deadlocks-e41f8f2c6f5d), blog post by 
[Eke Péter](https://medium.com/@petereke?source=post_page-----e41f8f2c6f5d--------------------------------)