Now that we understand the core concepts of DES and the role of the `SimulationEngine`, we can begin to construct actual simulation models. Think of the simulation model as a set of building blocks, that we can combine in various ways to model the behaviour of a system. In our SNA library, we have a few essential building blocks: `Generator`, `SimQueue`, `Server`, and `ResourcePool`.

Let's consider the types of systems we are working on. We typically model these systems by tracking their "activities". In a restaurant, customers arrive, they wait in lines, and they are served by waiters. The process generates **Loads**. We can think of these Loads as entities or objects that travel through our simulation model and are "processed." The Load represents the entities that move through the system. Each Load would represent, for example, a customer in a restaurant or a part in a manufacturing line. These loads flow through our simulation, experiencing various transformations and interactions.

These fundamental building blocks let us capture these interactions by modelling:
- Generator: The source of these loads, such as customers;
- Queue: Where these loads may wait, for example, the waiting area in a restaurant;
- Resource Pool: The resources needed to process each load, such as tables;
- Server: The service itself, such as a waiter taking orders and a chef preparing food.

# 3.1 Generator

The Generator is the component responsible for creating loads and injecting them into the simulation model. In a restaurant, the Generator would be the source of Customers. The Generator manages the arrival of customers. In a manufacturing line, the Generator may be responsible for introducing the raw material for the manufacturing of products.

The central concept of the Generator is to manage how the loads enter the system. This is achieved by defining an **Inter-Arrival Time Distribution**.

The inter-arrival time can be modelled using a probability distribution. This distribution defines the likelihood of different inter-arrival times occurring. For example, in some models, the arrivals are assumed to follow a Poisson process. This means that the number of arrivals in any given time interval follows a Poisson distribution. Because of the properties of the Poisson process, the inter-arrival times themselves are exponentially distributed. Therefore, we will focus on the exponential distribution. The **Probability Density Function (PDF)**, often written as $f(t)$, for an exponential distribution is as follows.


$$f(t) = \lambda e^{-\lambda t}, \quad t \geq 0$$

Where:
- $t$ is the inter-arrival time;
- $\lambda$ is the arrival rate (the average number of arrivals per unit of time);
- $e$ is the base of the natural logarithm.

While we are focusing on the exponential distribution for inter-arrival times, it is helpful to understand the relationship to the Poisson distribution, which describes the number of arrivals. The Poisson distribution is defined as:


$$P(X = k) = \frac{e^{-\lambda \tau} (\lambda \tau)^k}{k!}$$

This is the probability of seeing $k$ arrivals in a time interval of length $\tau$, where $\lambda$ is the average arrival rate. Note that the average number of arrivals is $\lambda \tau$.

In the example of a restaurant, the generator would create each new customer. The Generator also knows how often to generate new customers. It determines the time between customer arrivals. This is controlled using a random number generator and an inter-arrival time distribution. We can configure this generator using an inter-arrival time function.

When the generator is activated (which can be set to happen at simulation time 0), it schedules a new event called `GeneratorArriveEvent`. The customer will join the system. We can deactivate the generator using the `ScheduleStopGenerating` method, in which case the `IsActive` property will become false. The `ScheduleStartGenerating` method then sets a start time. Finally, the `HandleLoadGeneration()` method will generate the event again by calling a method that depends on the simulation model.

# 3.2 Queue

In many systems, Loads do not immediately receive service. They often need to wait before they can be processed. In our simulation models, we represent this waiting using a Queue. As we discussed, in a restaurant, the waiting line for tables is an example of a queue.

A Queue is, at its core, a waiting line. Our SNA library `SimQueue<TLoad>` class is designed for this. It provides a structured way to manage the order in which Loads are processed.

In order to enqueue loads to the Queue, we use the `TryScheduleEnqueue` method. This method schedules a new event, the `EnqueueEvent`, to add a load to the queue. The method attempts to add each Load and schedules an enqueue event. If the capacity has already reached the upper limit, the load cannot be enqueued, and the Load will balk. Balking means it will not be placed in the queue. Then, we also have the `TriggerDequeueAttempt` method. Finally, the `toDequeue` property controls whether an item can be dequeued from the queue, and this can be controlled using the method `ScheduleUpdateToDequeue`.

There are a few important properties of the Queue:
- Occupancy: The current number of Loads in the queue;
- Capacity: The maximum number of Loads the queue can hold. If the queue is full when a new Load tries to enqueue, that Load might be balked;
- Queue Discipline: The order that we are trying to enqueue events. `TryScheduleEnqueue` will be called.

The occupancy of the queue, $Q(t)$, is a random variable that represents the number of Loads present in the queue at a given point in simulation time $t$. The value of $Q(t)$ changes when Loads arrive (enqueue) or depart (dequeue). This can be described with the following formula:

```math
Q(t) = \begin{cases}
Q(t^-) + 1 & \text{if an arrival occurs at time } t \
Q(t^-) - 1 & \text{if a departure occurs at time } t \
Q(t^-) & \text{otherwise}
\end{cases}
```

For queuing systems, we can use the theory of Markov Chains to calculate the probabilities and performance of queuing systems. Specifically, we can use matrices to describe the state transitions, which can be the basis for the M/M/c/K/.

```math
Q=\begin{pmatrix}
-\lambda & \lambda \
\mu & -(\mu+\lambda) & \lambda \
&2\mu & -(2\mu+\lambda) & \lambda \
&&3\mu & -(3\mu+\lambda) & \lambda \
&&&&\ddots\
&&&&c\mu & -(c\mu+\lambda) & \lambda \
&&&&&c\mu & -(c\mu+\lambda) & \lambda \
&&&&&&c\mu & -(c\mu+\lambda) & \lambda \
&&&&&&&\ddots\
\end{pmatrix}
```

Where:
- $\lambda$ is the arrival rate;
- $\mu$ is the service rate per server;
- $c$ is the number of servers.

To find the steady-state probabilities of each state, we must resolve the following system of equations.


$$\mathbf{Q}\mathbf{p} = \mathbf{0}$$

Where:
- $Q$ is the transition rate matrix;
- $p$ is the vector of steady-state probabilities.

Queues, by their nature, often have a capacity limit, i.e. the maximum number of Loads they can hold. What happens when a new Load arrives at the queue, but the queue is already full? This is where the concept of balking comes into play.

Balking is the term used to describe a situation where a Load chooses not to enter a queue because the queue is already full. In other words, the Load balks at entering the queue. In our restaurant example, if the queue is full, and the customer is not able to wait.

Balking can significantly affect the performance of the system. For example, when the queue is not able to accept more customers, the rate of the service is affected, and, therefore, the number of Load that can be processed. We can measure a "balk rate", i.e. the ratio of balked loads to total arrivals. In a restaurant model, balking would represent customers who decide not to wait for a table because the waiting list is too long, and in that case, we would be recording that customers balked by some metric.

To quantify the impact of balking, we can define the balking probability and balking rate. The balking rate, $ρ_b$, is the proportion of arriving Loads that balk over a given period. We can estimate the balking rate by measuring the proportion of Load who balk during the simulation. For example, the balking rate is calculated using the following formula:


$$ρ_b = \frac{\text{Number of Balked Loads}}{\text{Total Number of Arrivals}}$$

By managing the flow of items into and out of the queue, the Queue component provides a realistic model of waiting and service in our simulation.

# 3.3 Resource Pool

In many systems, entities need access to limited resources to receive service. Think of tellers in a bank, machines in a factory, or tables in a restaurant. These resources are often shared among many loads, and the number of these resources is limited. This is where the `ResourcePool` comes into play.

The `ResourcePool` is used to model the availability and allocation of these resources. The resources managed in the `ResourcePool` are shared with the loads that have to go through the system. This is a fundamental concept.

The `ResourcePool<TResource>` class from our SNA library is designed to represent a pool of such resources. The `ResourcePool` maintains a list of available resources and allows Loads to acquire them when needed and release them when they are finished. For instance, in a restaurant, the ResourcePool might represent the set of available tables. When a customer (Load) arrives and can be seated, the `TryAcquire` method is called. If there is a resource available, the method returns a reference to that resource. If there are no resources available, it returns `null`. Finally, the `Release` method returns a resource to the pool, making it available for reuse.

It is important to understand the key difference between a `Queue` and a `ResourcePool`. A `Queue` holds Loads waiting to be served. A `ResourcePool` holds the resources that provide the service. In the restaurant example, the `Queue` is where customers wait for a table (a Load), and the `ResourcePool` is the set of tables themselves (resources).

Separating these two concepts between a `Queue` and a `ResourcePool` allows for more accurate modelling. A Load can be in a `Queue` waiting for a resource, and then, once a resource is available, the Load can acquire it and begin being served. By separating them, we can model and track the waiting time and the resource utilisation independently.

The amount of resources that are being used. We can calculate this in the following way:


$$\text{Resource Utilisation} = \frac{\sum_{i=1}^{c} i * P_i}{\text{Total Capacity}}$$

Where:
- $c$ is the number of resources;
- $i$ is the number of busy resources;
- $P_i$ is the probability that $i$ resources are busy.

In our restaurant example, utilisation would measure the number of tables.

# 3.4 Server

The `Server` is the component that provides service to the Loads within our simulation. In our restaurant example, the `Server` could be a Waiter (taking orders), a Chef (preparing food), or the Cashier (processing payments). The `Server` is a key component for determining the speed of the service.

The `Server<TLoad>` class encapsulates the core logic for handling this service. It us designed to manage the process of servicing the incoming Loads. For example, in a restaurant, it could be a waiter serving customers. The server has a limited capacity. Therefore, to manage this process, we need to know the structure and properties of the `Server`.

First, the `Server` capacity defines how many Loads the server can handle simultaneously. For example, a waiter can serve one customer (Load) at a time. Therefore, it has a set of properties to measure the service. A server has to start servicing the Load. The `TryStartService()` method attempts to do just that. It first checks the `Capacity`. After this, the code schedules the event, the `ServiceCompletionEvent`, and the OnStateChanged() is invoked. Once the Load has been served, it has to complete the service. The HandleServiceCompletion() method completes this action. Then, it will invoke the `OnLoadDeparted()` event and `OnStateChanged()` event.

By modelling a `Server` and the associated service time, we can capture the dynamics of service delivery, which is a key part of many simulations.

# 3.5 Interfaces

One of the most fundamental decisions we made was to heavily utilise interfaces. What are interfaces, and why are they so important?

In essence, an interface defines a contract. It specifies what methods and properties a class must have without dictating how those methods are implemented. This approach is a cornerstone of good object-oriented design and offers several significant benefits in our simulation context.

Interfaces allow us to decouple our components. For example, consider the `IScheduler` interface, which defines the methods for scheduling events. The SimulationEngine implements this interface. This means that any class that uses the `IScheduler` (like our simulation model components) does not need to know the specifics of how events are scheduled; it only needs to know that they can be scheduled. This makes the system more modular and allows us to change the scheduling implementation (e.g., to support different priority schemes or event management strategies) without affecting the rest of the system.

Another advantage of using interface is providing extensibility. Extensibility means that we can easily add new features and behaviours to the simulation engine without modifying the core code. This is incredibly important, as simulation requirements often change or become more complex over time. We need a system that can adapt and grow.

The `IRunStrategy` interface is a key enabler of this extensibility. Its purpose is to determine how the simulation runs, encompassing when it stops, and, optionally, whether or not it includes a warm-up period. This single responsibility makes it powerful and flexible.

Imagine we need to run simulations with very specific behaviours. For instance, we might need the simulation to run for a fixed duration, or perhaps we want to run the simulation until a specific number of events are executed, or you might want to stop the simulation if some metric reaches a certain value. Without a well-designed approach to extensibility, adding these different stopping conditions would quickly lead to problems. We might need to modify the core `SimulationEngine` code, introduce complicated conditional logic, and make it harder to maintain and test our code.

With the `IRunStrategy` interface, extending the simulation behaviour becomes incredibly straightforward. All we need to do is create a new class that implements the `IRunStrategy` interface. Within this new class, we implement the `ShouldContinue(IRunContext runContext)` method. This method contains the logic to determine when the simulation should stop. We might check the simulation time, count the number of events, or evaluate other specific conditions, all based on information provided by the `IRunContext`. When we run the simulation, we configure the `SimulationEngine` to use our new `IRunStrategy`.

The advantages of this approach are numerous. We do not need to modify the core `SimulationEngine` code, keeping the core logic clean and stable. When we are adding a new strategy, our new strategy is separate and isolated, preventing it from interfering with other components. The `IRunStrategy` is also easily testable in isolation and is reusable across different simulation models. This design provides a great deal of flexibility, allowing for easy switching between different simulation run behaviours.

Finally, the clear separation of concerns between the `IRunStrategy` and the `SimulationEngine` ensures that each component focuses on its specific task, promoting a more maintainable and robust system. Therefore, the `IRunStrategy` interface, and the design of our interfaces in general, provides a powerful mechanism for extending the functionality of our simulation engine without compromising its core design or introducing unnecessary complexity. This allows us to easily adapt the simulation engine to a wide range of scenarios, empowering us to create sophisticated and flexible simulation models.

# 3.6 Interface Segregation Principle (ISP)

Now, let's talk about the design of these two interfaces, `IScheduler` and `IRunContext`, and why we chose to separate them. At first glance, they might seem like they could be combined into one interface, but splitting them offers significant advantages. It is a great example of the Interface Segregation Principle, a core principle of SOLID design.

The `IScheduler` interface has a single, clear responsibility: To schedule events. This is the interface that the `SimulationModel` uses to schedule events, such as a customer arriving at a restaurant or a part entering the manufacturing line. It exposes only the necessary functionality for scheduling events. This makes the `IScheduler` easy to understand, test, and use.

The `SimulationModel` only needs the ability to request that events be scheduled. The `SimulationModel` does not need to know the internal details of how the `SimulationEngine` manages the FEL. It calls the `Schedule` method, and the `SimulationEngine` handles the rest. By using an interface, we keep the model focused on what needs to be done and the SimulationEngine focused on how those events are executed.

The interface ensures that the implementation detail is hidden, and the `SimulationModel` does not get tightly coupled with the implementation.

The `IRunContext` interface focuses on providing context to the `IRunStrategy` during the simulation run. The `IRunStrategy` needs access to the current simulation time `ClockTime` and the number of executed events `ExecutedEventCount` to determine when to stop the simulation. The `IRunContext` is a read-only interface. The `IRunStrategy` cannot modify the simulation state directly through this interface.

Now, let's connect our choices to the ISP, which is part of the SOLID principles. SOLID is an acronym representing five important principles for designing object-oriented software: 
1. Single Responsibility Principle, 
2. Open/Closed Principle, 
3. Liskov Substitution Principle, 
4. Interface Segregation Principle (ISP), and
5. Dependency Inversion Principle.

ISP states that clients should not be forced to depend on methods they do not use. In other words, a class should not be forced to implement interfaces that it does not need. The more specific our interfaces are, the better. The ISP is about avoiding "fat" interfaces. A "fat" interface is one that defines a large number of methods, some of which are irrelevant to certain implementing classes. Thus, our `IScheduler` interface is designed for a specific purpose: Scheduling events. The `IRunContext` interface is also designed for a specific purpose: Providing read-only simulation context. The interfaces are small and focused, making it easier to modify one component without affecting others.

# 3.7 Encapsulation and State Protection with the ISP

When we look at the source code for our `Server` component, and for other core components like the `Generator` and `SimQueue`, we will notice a key design decision: They each implement two distinct interfaces. For the `Server`, these are the public `IServer<TLoad>` and the internal `IOperatableServer<TLoad>.` This is not an accident; it is a deliberate and powerful design pattern that is fundamental to how our simulation engine remains robust, safe, and easy to maintain. Let's explore why we do this.

First, we have the public `IServer<TLoad>` interface. Think of this as the "front door" or the public-facing counter of our server. It defines all the actions that other components in the simulation are allowed to perform. Another component, like a `SimQueue`, can use this interface. It provides a safe, well-defined contract for external collaboration. This is the face the `Server` shows to the rest of the simulation world.

In contrast, we have the internal `IOperatableServer<TLoad>` interface. This is the "secret key" to the server internal control room. The `internal` keyword is critical here, as it restricts access to only code within the same project assembly. This interface exposes powerful methods, like `HandleServiceCompletion`, that directly manipulate the server core state. These are not actions that any external component should be allowed to trigger randomly. The only intended user for this interface is the `ServerServiceCompleteEvent` which is an event that the server creates and schedules for itself.

This separation is crucial for ensuring the simulation runs correctly. We call this encapsulation and state protection. If the `HandleServiceCompletion` method were part of the public interface, any component could call it at any time. This could lead to simulation chaos: A load could be marked as "complete" before its service time has actually elapsed, or a load that was never even in service could be removed, corrupting the server state and leading to invalid results. By hiding this method behind an internal interface, we protect the server logical integrity and guarantee that a service can only be completed by the trusted event that was scheduled for that exact purpose.

So, how does this "secret handshake" actually work? The magic happens inside the `Execute` method of the `ServerServiceCompleteEvent`. The event holds a reference to its `OwningServer`, but it is typed as the public `IServer`. When it is time to execute, the event needs to perform its privileged action. It does this by checking `if (OwningServer is IOperatableServer<TLoad> completer)`. This is the handshake. It asks, "I know you are a server, but are you the kind of server that I can operate on internally?" Since our `Server<TLoad>` class implements both interfaces, this check succeeds. The event temporarily gains access to the internal methods and can safely call `HandleServiceCompletion`, ensuring the correct simulation flow.

# 3.8 Dependency Injection and the Dependency Inversion Principle (DIP)

Now that we understand how interfaces provide contracts and enable extensibility, let's discuss the mechanism that brings it all together: Dependency Injection. This technique is the practical application of the Dependency Inversion Principle, which is the "D" in the SOLID design principles.

The DIP states two things: First, that high-level modules should not depend on low-level modules; both should depend on abstractions (like interfaces). Second, abstractions should not depend on details; details should depend on abstractions. This might sound complex, but it simply means that we should avoid having a class directly create the objects it needs to do its job. Instead, those objects, or "dependencies," should be supplied from the outside. The process of supplying these dependencies is called **Dependency Injection**.

A perfect illustration of this principle is the constructor of our `SimulationEngine`. The `SimulationEngine` is our high-level module; its primary responsibility is to orchestrate the simulation run. To do its job, it needs several other components: A simulation model to execute, a logging mechanism, a run strategy, and potentially a tracer. These are its dependencies—the low-level details.

If we look at the `SimulationEngine` code, we will not find lines that create these dependencies. If we did that, the SimulationEngine would be tightly coupled to those specific implementations, making it rigid and difficult to test or modify. Instead, the `SimulationEngine` constructor accepts a single `SimulationProfile` object. This profile acts as a container for all the dependencies the engine needs. The specific model, logger factory, and run strategy are all configured outside of the engine and passed in through this profile. The `SimulationEngine` does not know or care how these objects were created; it only knows that they fulfil the contracts defined by their respective interfaces, like `ISimulationModel` and `IRunStrategy`. This is Dependency Injection in action.

The benefits of this approach are immense. It makes the `SimulationEngine` incredibly flexible. We can run a simulation of a restaurant model or a manufacturing model simply by providing a different `SimulationProfile` with the appropriate model instance. The engine itself does not change at all.

This design also dramatically improves testability. When we want to unit test the `SimulationEngine`, we can easily create a `SimulationProfile` containing mock dependencies. For instance, we can inject a mock `ISimulationModel` to test how the engine handles event processing, or we can use the `NullLogger` to run tests without generating any log output. This allows us to test the engine logic in isolation.

Finally, it enhances maintainability. Imagine we want to switch from logging to the console to logging to a file. We do not need to touch the `SimulationEngine` code. We only need to change the configuration where we create the `SimulationProfile` to provide a different logger factory. By following the DIP, we have created a system where components are decoupled, independently replaceable, and highly adaptable, which are all hallmarks of a robust and professional software architecture.

