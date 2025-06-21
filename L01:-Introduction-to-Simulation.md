In computer science, we are learning to build and analyse complex systems. But how do we know if our design will work effectively before we spend months building it? How do we test different algorithms under various conditions without crashing a real system? The answer is simulation.

Simulation is like a virtual laboratory where you can experiment with different scenarios, test our ideas, and predict the behaviour of our systems without the real-world consequences. It is used to design efficient computer networks, optimise traffic flow on the internet, and even model the spread of viruses. By learning about simulation, we will gain a powerful tool for understanding and improving the world around us.

# 1.1 Simulation

Simulation is the process of imitating how a real-world process or system operates over time. Simulation involves creating an artificial history of a system and then observing that history. By analysing this artificial history, we can draw conclusions about the behaviour and characteristics of the real system.

While simulation is often used to study real-world systems, it's more accurate to say that simulation is about studying any system where you can define rules and relationships, whether that system exists in the real world or is purely theoretical or hypothetical. While an RPG with auto-play does create an artificial history by playing the game on its own, it's usually not a good example of a simulation in the scientific sense. The main reason is that RPGs are heavily stylised and designed for entertainment, not to accurately represent a specific real-world system. There's also no real-world data to validate whether the auto-play's behaviour is accurate. The artificial history is mainly for progressing through the game's narrative and character development. However, if you were to use the auto-play mode to rigorously study the AI's decision-making process, then it could be considered a simulation environment for the AI itself, but even then, the focus is on understanding the AI, not a broader real-world process. In short, the goal of simulation is typically inference (learning about the system) or optimisation (improving the system), whereas the goal of an RPG auto-play is progression or entertainment.

A customer queue in a fast food restaurant is a great example of a real-world system. A real-world system is simply a collection of interacting components that work together to achieve a specific purpose. In the case of the restaurant queue, the components are the customers, servers, and the queue itself, and the purpose is to serve customers efficiently. We can then use simulation to study how those components interact and to optimise the system to improve things like customer waiting times.

# 1.2 Models

The way a system behaves as time passes is studied by building a simulation model. This model consists of a set of assumptions about how the system operates. These assumptions are expressed as mathematical, logical, or symbolic relationships between the entities (the objects of interest) within the system. So, in the restaurant, customers and servers are entities, and the relationships are things like customers arriving, ordering food from the servers, and then the servers preparing the food.

Once developed and validated (checked to make sure it's accurate), the model can be used to explore a variety of "what if" questions about the real-world system. We can simulate potential changes to the system to predict their impact on performance. For example, in our fast food restaurant example, we can explore the following questions:

- What if we hire one more server?
- What if we change the restaurant layout to improve customer flow?
- What if we implement a new ordering system that reduces the service time by 10%?

The "impact on performance" is how those changes affect things we care about, like how long customers have to wait, how many customers we can serve per hour, and how busy the staff are. So, we can use the simulation to see if hiring more staff would actually reduce waiting times enough to justify the cost, or if a self-service kiosk would speed things up overall.

Simulation can also be used to study systems that are still in the design phase, before they are actually built. Using simulation to plan the layout of the restaurant is a great example of how it's used in the design phase. We can test different layout options in the simulation to see which one leads to the best customer flow and the shortest waiting times, before we even start building the restaurant.

So, simulation modelling is valuable both as an analysis tool for predicting the effects of changes to existing systems and as a design tool for predicting the performance of new systems under different conditions.

In some cases, we can create a model that is simple enough to be solved using mathematical methods. Such solutions might involve techniques from calculus, probability theory, or algebra. The solution typically consists of one or more numerical values, called measures of performance of the system. Examples include average response time, throughput, and utilisation.

However, many real-world systems are so complex that their models are virtually impossible to solve mathematically. In these cases, we can use computer-based simulation to imitate the system's behaviour over time. During the simulation, data is collected as if we were observing the real system. This simulation-generated data is then used to estimate the measures of performance of the system.

# 1.3 Discrete Event Simulation (DES)

There are many different ways to build a simulation model. One of the most common and powerful techniques is called discrete-event simulation (DES). It's particularly well-suited for modelling systems where things happen at specific points in time.

In discrete-event simulation, we focus on the events that change the state of the system. Think of it like a series of snapshots, where each snapshot is taken only when something significant happens. The simulation then jumps from one event to the next, tracking how the system changes over time. To manage this, the simulation maintains an ordered list of all scheduled future events, known as the Future Event List (FEL). The simulation engine simply pulls the next-most-imminent event from the FEL, advances the clock to that event's time, and executes it.

In our fast-food restaurant example, the events might be a customer arriving, a customer placing an order, a server completing an order, or a customer leaving. The simulation would focus on these events and how they affect the queue length, waiting times, and other performance metrics.

| Key Characteristics of DES | |
| -------- | ------- |
| Discrete Time	| Time is not continuous; the simulation progresses in discrete steps, triggered by events. |
| Event-Driven	| The simulation is driven by the occurrence of events. |
| State Changes	| The state of the system changes only at the time of events. |

# 1.4 Running Experiments and Replications

Sometimes, we want to understand the overall performance of a system, not just what happens in a single, specific scenario. To do this, we run the simulation many times, each time with slightly different inputs, and then look at the average results. Think of it like running the fast-food restaurant for many different lunch rushes to see how it performs on average.

To organise these multiple simulation runs, we use a simulation table that focuses on the inputs and outputs of each run. This table helps us understand how different factors affect the system's overall performance.

Here's how it works:

1. Identify the Inputs: First, we need to decide which factors we want to vary in our simulation. These are the inputs to the simulation. In our fast-food restaurant, inputs might be:

   - Average Customer Arrival Rate: How many customers arrive per hour, on average?
   - Average Service Time: How long does it take to serve each customer, on average?
   - Number of Servers: How many employees are working at the ordering stations?

2. Identify the Response (Output): Next, we need to decide what we want to measure as the output of the simulation. This is the response that we're interested in. In our restaurant, the response might be:

   - Average Customer Waiting Time: How long do customers have to wait in line, on average?
   - Throughput (Customers Served Per Hour): How many customers can the restaurant serve per hour?
   - Server Utilisation: How busy are the servers, on average?

3. Create the Simulation Table: Now, we create a table to organise our simulation runs. The table will have these columns:

   - Repetition (i): A number representing each individual run of the simulation.
   - Input 1, Input 2, ...: Columns for each of the inputs that we're varying.
   - Response (y): A column for the output that we're measuring.

4. Run the Simulation Multiple Times: For each row in the table (each repetition), we do the following:

   - Choose Input Values: We select the values for the inputs for that repetition. We might choose these values randomly from a range, or we might systematically vary them to see how they affect the response.
   - Run the Simulation: We run the simulation with those input values.
   - Record the Response: We record the value of the response that we measured from that simulation run.

5. Analyse the Results: After we have run the simulation for many repetitions, we can analyse the results to see how the inputs affect the response. For example, we can calculate the average response and see how it changes as we vary the inputs. We can also use statistical methods to estimate the uncertainty in our results.

For example, our simulation table might look something like this:

| Repetition (i) | Avg. Arrival Rate (customers/hour) | Avg. Service Time (minutes) | Avg. Waiting Time (minutes) |
| -------- | ------- | ------- | ------- |
| 1 | 12 | 3 | 2.5 |
| 2 | 15 | 3 | 4.1 |
| 3 | 10 | 2.5 | 1.8 |
| ... | ... | ... | ... |

By analysing this table, we can learn how the average arrival rate and service time affect the average waiting time in the restaurant. This information can help us make better decisions about staffing levels, ordering processes, and other factors that affect the restaurant performance.

# 1.5 Queueing Systems

Now that we know how to organise a simulation using a simulation table, let's start applying these concepts to a specific type of system: queuing systems.

A queue is simply a waiting line. We encounter queues every day – waiting in line at a fast-food restaurant, waiting for a bus, or waiting for a web page to load. Every queuing system has a few key components:

- Jobs: These are the things that need service, for example the customers;
- Servers: These are the resources that provide the service, for example the cashiers;
- The Queue Itself: The waiting line where customers wait for service.

We can also describe a queuing system in more formal terms:

- Arrival Process: How do customers arrive? Do they arrive randomly, or in batches?
- Service Time: How long does it take to serve each customer?
- Number of Servers: How many servers are available?
- Queue Discipline: What's the order in which customers are served (e.g., first-come, first-served, priority-based)?

By understanding these key components and characteristics, we can build a simulation model of the queuing system and use it to analyze its performance.

# 1.6 Terminating vs. Non-Terminating (Steady-State) Simulations

There are two primary types of discrete-event simulations:

1. Terminating Simulations:

These simulations have a natural, well-defined end point.

Examples: A bank that opens at 9 AM and closes at 5 PM; a construction project that ends when the building is complete; a single combat scenario in a wargame.

Statistics: In these systems, the initial state (an empty bank at 9 AM) is a natural part of the system's life. All data, from the beginning to the end, is typically considered valid and is included in the final statistics. These simulations do not need a warm-up period.

2. Non-Terminating (Steady-State) Simulations:

These simulations are intended to analyze systems that run continuously for long periods. The goal is to understand the long-term, average behavior of the system once it has "settled down."

Examples: A manufacturing facility that runs 24/7; a call center that is always staffed; a computer network's long-term packet throughput; a national supply chain.

Statistics: These are the systems that require a warm-up period.

When we start a simulation of a steady-state system, we have to begin from some initial state. This is almost always an artificial, unrepresentative state.

The Classic Example: A 24/7 Factory

Imagine we want to find the average time it takes to produce a widget (the "cycle time") in a factory that runs continuously.

Simulation Start (Time 0): We start the simulation. The factory is pristine, empty, and idle. There are no parts on the conveyor belts, no queues at any station.

The First Widgets: The first few widgets that enter the system will fly through with unrealistic speed. They encounter no congestion and no waiting.

The Bias: If we include these first few widgets in our average cycle time calculation, our result will be artificially low and not representative of the factory true, long-term performance (where queues build up and resources are contended).

This effect is called initialisation bias.

The Solution: The Warm-Up Period

The warm-up period is the time we let the simulation run without collecting statistics to allow it to move from its artificial initial state to a more typical, "steady state."

The process is:
1. Start Simulation: The model begins running from its empty state.
2. Warm-Up Phase: The simulation runs for a specified "warm-up time." During this phase, events are processed, queues build up, and the system becomes realistically busy. Crucially, statistics are either not collected, or they are discarded.
3. End of Warm-Up / Start of Steady-State: At the end of the warm-up period, we command the model to reset all its statistics counters.
4. Collection Phase: The simulation continues to run. Now, any statistics collected (like cycle time, queue length, etc.) are free from initialisation bias and are representative of the system's long-term behavior.