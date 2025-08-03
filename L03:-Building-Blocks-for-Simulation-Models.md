Now that we understand the core concepts of DES and the role of the `SimulationEngine`, we can begin to construct actual simulation models. Think of the simulation model as a set of building blocks, that we can combine in various ways to model the behaviour of a system. In our SNA library, we have a few essential building blocks: `Generator`, `SimQueue`, `Server`, and `ResourcePool`.

Let's consider the types of systems we are working on. We typically model these systems by tracking their "activities". In a bank, customers arrive, they wait in lines, and they are served by tellers. The process generates **Loads**. We can think of these Loads as entities or objects that travel through our simulation model and are "processed." The Load represents the entities that move through the system. Each Load would represent, for example, a customer in a restaurant or a part in a manufacturing line. These loads flow through our simulation, experiencing various transformations and interactions.

These fundamental building blocks let us capture these interactions by modelling:
- Generator: The source of these loads, such as customers;
- Queue: Where these loads may wait, for example, the waiting area in a restaurant;
- ResourcePool: The resources needed to process each load, such as tables;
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
