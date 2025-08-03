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

Let's formally define the FEL. We can view the FEL as a sequence of events, denoted by $E = {e_1, e_2, ..., e_n}$, where each event, $e_i$, is associated with a specific time, $t_i$. The execution time, $t_i$, of event $e_1 represents the simulation clock time at which the event is scheduled to occur.

The key property of the FEL is that it is ordered by time. This ensures that events are processed in the correct sequence. Mathematically, this is expressed as $t_1 \leq t_2 \leq ... \leq t_n$. The simulation clock, denoted by $T$, represents the current simulation time. The simulation engine processes events from the FEL by repeatedly selecting the event with the minimum time, $t_1$ (the event at the head of the list) such that $T = t_1$.

In the context of algorithmic complexity, the `PriorityQueue` implementation in .NET has a time complexity of $O(log n)$ for both enqueueing and dequeueing operations, where $n$ is the number of events in the queue. This logarithmic complexity makes `PriorityQueues` very efficient for managing large numbers of events.
