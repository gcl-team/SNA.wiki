Now that we understand the core concepts of DES and the role of the `SimulationEngine`, we can begin to construct actual simulation models. Think of the simulation model as a set of building blocks, that we can combine in various ways to model the behaviour of a system. In our SNA library, we have a few essential building blocks: `Generator`, `SimQueue`, `Server`, and `ResourcePool`.

Let's consider the types of systems we are working on. We typically model these systems by tracking their "activities". In a bank, customers arrive, they wait in lines, and they are served by tellers. The process generates **Loads**. We can think of these Loads as entities or objects that travel through our simulation model and are "processed." The Load represents the entities that move through the system. Each Load would represent, for example, a customer in a restaurant or a part in a manufacturing line. These loads flow through our simulation, experiencing various transformations and interactions.

These fundamental building blocks let us capture these interactions by modelling:
- Generator: The source of these loads, such as customers;
- Queue: Where these loads may wait, for example, the waiting area in a restaurant;
- ResourcePool: The resources needed to process each load, such as tables;
- Server: The service itself, such as a waiter taking orders and a chef preparing food.
