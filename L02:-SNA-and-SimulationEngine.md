In computer science, we are constantly striving to build and analyse complex systems. However how can we be sure our designs are effective before we commit significant resources to implementation? How can we rigorously test different algorithms under various conditions without the risks and costs of real-world trials? As we discussed in our previous lecture, the answer lies in simulation. It is like having a virtual laboratory, a powerful tool that allows us to imitate the behaviour of real-world (or even hypothetical) processes or systems over time. By creating an artificial history of a system, we can then observe that history and gain valuable insights. In short, simulation provides a powerful tool for understanding, testing, and optimising systems. However, simulation is a broad concept encompassing many techniques. Today, we will be delving into a specific type of simulation: **Discrete Event Simulation (DES)**, which is at the heart of our library, SNA.

# 2.1 DES and Reviewing SNA Core Concepts

In DES, the state of the system changes at discrete points in time. This means that the simulation jumps from one event to the next. We have events. In the fast-food restaurant queue that we have been using as an example, a customer arrives is an example event. A customer departs is another event. In a manufacturing line, we have similar events, about parts arriving, starting to be processed, and finishing processing. These systems, despite their apparent differences, share a common pattern: they can all be described by entities, events, processes, and interactions, making them perfect candidates for modelling with DES and with our SNA library.

We can quickly remind ourselves of what DES relies on, the main components:
- Discrete Time: In DES, time is not continuous. Instead, the simulation progresses in distinct steps, driven by events.
- Event-Driven: The simulation is driven by the occurrence of events. Every event is a trigger for change.
- State Changes: The system state changes occur only at the time of the events.

To successfully build simulations using SNA, we need to understand its core concepts. Let's quickly review:
- System: This defines the scope of our model (e.g., the fast-food restaurant, a bank branch, or a manufacturing plant).
- Loads: These are the things that move through the system (e.g., the customers in the bank).
- Events: The occurrences that trigger changes within the system.
- State Variables: These are the things that we measure. They help to understand the system behaviour.
- Clock: The timekeeper of the simulation. It advances only when an event occurs.
- Resources: These are the assets used by loads (e.g., tellers in a bank).

Now, to manage all of these events, we rely on the **Future Event List (FEL)**. The FEL is an ordered list of all scheduled future events, sorted by the time they are to occur. The job of the simulation engine, which will discuss next, is relatively simple: It just has to pull the next event scheduled to happen from the FEL. The simulation engine takes the earliest event, advances the clock to that event's time, and then executes the event.

# 2.2 About FEL

The FEL is a crucial component of any DES system. Its design can greatly impact the simulation efficiency. One of the most common and efficient ways to implement the FEL is using a `PriorityQueue`. This is a special type of queue where each item (in our case, each event) has a priority associated with it.

How it Works:
- When an event is scheduled, the simulation engine inserts the event into the `PriorityQueue`, assigning it a priority based on its execution time.
- The `PriorityQueue` automatically keeps the events ordered. It is like having a fast-moving queue where the most urgent event always goes to the front!
- When the simulation engine needs to process an event, it simply retrieves the event with the highest priority (i.e., the earliest execution time) from the queue. This is typically a very fast operation, often taking only a fixed amount of time, regardless of how many events are in the queue.

Why do we use `PriorityQueue`?
- Efficiency: The `PriorityQueue` data structure is highly optimised for retrieving the element with the highest priority quickly, as well as for adding new elements in the correct place.
- Ordering: Ensures that events are processed in the correct chronological order.
- Performance: The use of a `PriorityQueue` ensures good performance even when the simulation involves thousands or even millions of events.

Let's formally define the FEL. We can view the FEL as a sequence of events, denoted by $E = {e_1, e_2, ..., e_n}$, where each event, $e_i$, is associated with a specific time, $t_i$. The execution time, $t_i$, of event $e_1$ represents the simulation clock time at which the event is scheduled to occur.

The key property of the FEL is that it is ordered by time. This ensures that events are processed in the correct sequence. Mathematically, this is expressed as $t_1 \leq t_2 \leq ... \leq t_n$. The simulation clock, denoted by $T$, represents the current simulation time. The simulation engine processes events from the FEL by repeatedly selecting the event with the minimum time, $t_1$ (the event at the head of the list) such that $T = t_1$.

In the context of algorithmic complexity, the `PriorityQueue` implementation in .NET has a time complexity of $O(log n)$ for both enqueueing and dequeueing operations, where $n$ is the number of events in the queue. This logarithmic complexity makes `PriorityQueues` very efficient for managing large numbers of events.

# 2.2 Choosing `double` for `ClockTime`

We have already discussed the fundamental concepts of DES and the central role of the clock in driving the simulation. Now, let's explore a key design decision that impacts the accuracy and flexibility of our SNA library: The choice of the `double` data type for representing the `ClockTime`. 

You might wonder, "Why `double`? Why not use an integer (like `int`) or a floating-point number (like `float`)?" The answer lies in the need for representing time with the necessary precision and flexibility that is critical for the proper functioning of our models.

Let's consider the alternatives and their limitations. Using an integer (an `int`) might seem appealing due to its simplicity and the potential for faster mathematical operations. Integers are ideal for representing whole numbers, but time, in the real world, is rarely expressed in whole units. For example, if we were to try to represent time using only seconds, we could not express events within the second. Further, in such a system, we would need to represent all time in terms of a very small unit (e.g., milliseconds or even microseconds). This would work, but we would lose a great deal of precision and flexibility. To use integers well, we would need to choose a suitable time unit.

Alternatively, we could use a `float`, a single-precision floating-point number. This gives us more precision than an integer, but at the cost of losing some precision. Also, `float` can sometimes introduce small inaccuracies due to the way floating-point numbers are stored on the computer. These minor inaccuracies could lead to errors in the precise timing of events within the simulation.

`DateTime` in .NET is another option that we can consider. This data structure is designed to represent a specific moment in time, including date and time information. However, `DateTime` is generally not suitable for the `ClockTime` in DES for several reasons. First, `DateTime` includes calendar components like the year, month, and day, which are typically irrelevant in a DES simulation and add unnecessary complexity. `DateTime` also handles time zones, which are also irrelevant for most DES simulations. These properties add a performance overhead when calculating the time.

The `double` data type, a double-precision floating-point number, provides the ideal solution. It gives us the necessary precision to represent a wide range of simulation times. It also offers a flexible way to represent time using a unit of our choice. For example, the `double` value might represent the number of seconds past a start time, and our simulation would be able to represent a sub-second event. Moreover, double has a wider range than float, meaning we can simulate longer time horizons without the risk of overflow. Although mathematical operations on `double` are generally slower than integer operations, the increased precision and flexibility of double make it the most suitable choice for our DES library, SNA. However, we must be aware of the inherent limitations of floating-point numbers and take care when comparing double values for equality, usually by using a small tolerance.

# 2.3 Concurrency and the Role of `lock`

Modern computer systems often have multiple processing units (cores), and many applications benefit from using them. This means we might want to execute parts of our simulation concurrently, using multiple threads or tasks to speed up the process. For example, it might be desirable to run the code for individual events on separate threads, allowing events to execute in parallel. However, to introduce this concept, there must be thread-safety considerations.

When multiple threads access and modify shared resources (like the FEL or parts of the simulation model), we must ensure that these accesses happen in a controlled manner. Without this, we can introduce race conditions, where the results of our simulation become unpredictable and incorrect.

To address this challenge, we use mechanisms for synchronisation. One of the most fundamental synchronisation tools in C# is the `lock` statement. In our `SimulationEngine`, `lock` ensures that only one thread can access and modify a particular critical section of code at any given time.

When a thread enters a `lock` block, it attempts to acquire an exclusive lock on a specific object (often referred to as a lock object). If the lock is available, the thread acquires the lock and can safely execute the code inside the block. If the lock is already held by another thread, the current thread blocks (waits) until the lock becomes available. When the thread exits the `lock` block (or an exception occurs), the lock is released, allowing another waiting thread to acquire it.

In the SNA `SimulationEngine` code, the `lock` statement is used to protect the FEL. Remember, the FEL is a `PriorityQueue`, and we need to be sure that only one thread is manipulating the `PriorityQueue` at a time, or we could get corrupted data. This is how the SimulationEngine makes it thread-safe.

Using `lock` is essential for building robust, concurrent applications. However, it is also important to be aware of the potential drawbacks because excessive locking can reduce performance if many threads are constantly competing for the same locks. This is why we try to ensure that our lock sections are as small as possible. Also, if threads lock multiple resources in different orders, that could cause a deadlock.

# 2.4 Scheduling Events

Now, let's examine how we add events to the system.

The `Schedule()` method is the critical mechanism for adding new events to the FEL. This is where the simulation engine receives instructions about when specific events should occur, which in turn governs the sequence of actions in our simulation.

This method takes two key parameters: First, the `AbstractEvent` itself, which represents the action to be taken. Secondly, it takes a `double` value representing the time at which the event should occur. This time is always in simulation time units, as the `ClockTime` of the simulation is set in these units.

Before an event is placed in the FEL, it is assigned a unique identifier: the `EventId`. The `EventId` is essential for tracing, debugging, and understanding the execution flow of events. This ensures that each event in the simulation can be uniquely identified and tracked throughout its lifecycle.

To guarantee that each event gets a unique `EventId` even in a multi-threaded environment, we use the `Interlocked.Increment()` method. `Interlocked.Increment()` is a thread-safe operation in .NET. It is designed for situations where multiple threads might be trying to update a shared counter (in this case, the internal `_eventCounter`). It performs an **atomic increment**. This means that the increment operation is guaranteed to complete without interruption from other threads.

After the `EventId` has been assigned, the code then uses the `lock` statement to ensure that the operation is thread-safe. This is crucial since we are manipulating the `PriorityQueue` from inside the thread. From there, the event is added to the `PriorityQueue` at the scheduled execution time.

Another feature is the possibility of scheduling an event using a delay, which is relative to the current `ClockTime`. However, this scheduling is always done at an absolute time inside of the `Schedule()` method.

# 2.5 Configuring the Simulation Execution with Profile

Before we dive into how the simulation is executed, it is important to understand how the simulation run itself is configured. This is where the `SimulationProfile` comes into play. The `SimulationProfile` is a class that encapsulates all the settings and configurations for a single simulation run.

One of the most powerful uses of simulation is to run multiple scenarios or experiments. We might want to see how the system behaves under different conditions. For example, what happens if we change the arrival rate of customers or the speed of a machine? This is how we get the most value from simulation. The `SimulationProfile` is our way of organising all the settings for each of these simulation runs. It is a container that holds all the information the `SimulationEngine` needs to run the simulation.

In addition, in many real-world systems, we do not know all the inputs with certainty. For example, we may not know exactly how long it will take to serve a customer, or the exact time between customer arrivals. These inputs are often random or variable. **Monte Carlo simulation** addresses this challenge by running the simulation many times, each time with a slightly different set of inputs. Think of it like running the simulation with a range of random numbers to generate each result.

How does this connect with the `SimulationProfile`? First, we identify the uncertain inputs in our simulation model. These are the parameters we do not know with certainty. Secondly, we create multiple `SimulationProfile` instances. Each profile represents a different set of inputs. These profiles are created to investigate the model behaviour under varying sets of conditions. In the profile, we set the values of our uncertain inputs to different values. Usually, these values are generated from a probability distribution.

Next, we run each `SimulationProfile` using the `SimulationEngine`. Each run will produce a different result, because of the different inputs. The main reason is that the initial condition of the events, such as the arrival time, are always different. By analysing the results from all the runs, we can get a sense of the average performance of the system, as well as the range of possible outcomes and the probability of different outcomes.

The basic idea of Monte Carlo can be summarised by the following. Let's say we want to estimate the value of some quantity, let's call it $\theta$. We can use Monte Carlo methods to estimate $\theta$ using the mean:

$$\hat{\theta} = \frac{1}{N} \sum_{i=1}^{N} \theta_i$$

Where:
- $\hat{\theta}$ is the Monte Carlo estimate of $\theta$.
- $N$ is the number of simulation runs.
- $\theta_i$ is the result of the $i$-th simulation run (e.g., average waiting time, utilisation rate).

# 2.6 Running the Simulation

Now that we understand the role of the `SimulationProfile` and how we add events to the FEL, let's dive into the heart of the simulation process: the `Run()`.

The `Run()` method orchestrates the entire simulation lifecycle. Think of it as the conductor of an orchestra, guiding the simulation from start to finish. At its core, the `Run()` method is a loop. This loop repeatedly performs a few critical steps, which form the engine of our simulation:

1. Gets the next event from the FEL (the event with the earliest scheduled time);
2. Advances the simulation clock (using `ClockTime`) to the execution time of the event;
3. Executes the event (by calling its `Execute()` method);
4. Checks the `IRunStrategy` to determine if a stopping condition is met.

During event execution, the event code can schedule other events, which are added to the FEL. This is the primary mechanism for entities moving through the system, and the simulation model changing over time.

The `IRunStrategy` is the mechanism that controls when the simulation should run. It provides a defined approach to stopping our simulation. The `IRunStrategy` gives us control over the simulation execution. The `IRunStrategy` defines the stopping conditions.

SNA library provides a range of concrete implementations of the `IRunStrategy`, offering flexibility in how we can control the simulation. Different strategies offer various ways to control a simulation execution, so we can tailor the model to specific objectives.

- The `AbsoluteTimeRunStrategy` runs the simulation for a fixed amount of absolute simulation time;
- The `EventCountRunStrategy` lets us run the simulation until a specific number of events have been processed. This is particularly useful when we want to run a simulation for a fixed number of events;
- The `DurationRunStrategy` lets us run the simulation for a specific duration of time;
- The `ConditionalRunStrategy` provides a more flexible option, where the simulation can be run using a function that defines when to stop the simulation.

The IRunStrategy interface defines two key methods: `WarmupEndTime` and `ShouldContinue()`.

`WarmupEndTime` is optional. If our simulation includes a warm-up period, this property specifies the simulation time when the warm-up phase ends, allowing the model to reach a steady state before collecting statistics. 

The most important method is `ShouldContinue(IRunContext runContext)`. This method is called at the beginning of each iteration of the simulation main loop. It is responsible for checking whether or not the simulation should continue.

The `Run()` method, combined with the `SimulationProfile` and the `IRunStrategy`, provides a flexible and powerful way to control the simulation's execution. The `IRunStrategy` gives us complete control over when the simulation runs and when the warm-up period, if any, ends, and when the simulation finally stops.
