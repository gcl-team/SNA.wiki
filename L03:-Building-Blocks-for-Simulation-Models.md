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