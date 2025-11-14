The field of Discrete Event Simulation (DES) is dominated by established, powerful, GUI-driven platforms. Commercial tools in the market offer immense value for visual modelling and analysis, particularly in industrial and manufacturing domains.

However, for modern software development teams, this traditional paradigm introduces significant friction:
* Workflow Integration: GUI-based models are often opaque "black boxes" that resist version control, automated testing, and integration into CI/CD pipelines;
* Developer Experience: They force a context switch away from the code-centric environment where engineers are most productive, often requiring specialised skills outside the core development team;
* Cost and Licensing: The commercial licensing models can be prohibitive for individual teams or for running large-scale automated experiments as part of a development workflow.

This creates a critical gap for the professional software engineer, architect, or SRE who needs to model system performance as a core part of their design and development process.

**SNA was built to fill this gap**.

It is founded on the belief that for developers, the model is the code. SNA is a code-first, lightweight, and .NET-native library designed to treat simulation as a first-class engineering discipline, not a separate analytical task.

We provide a solution for engineers who require:

* A Code-as-Model Paradigm: Simulation models that can be open-sourced in Git, versioned, and built and tested automatically.
* A Developer-Centric API: An idiomatic C# experience that feels natural to a .NET developer, without the overhead of a complex UI.
* Seamless Integration: The ability to embed performance and cost modelling directly into the existing software development lifecycle.

SNA is not intended to replace the traditional platforms. It is a new choice for a new user: the professional developer who needs to answer hard questions about system performance and cost with the same rigour and automation they apply to the rest of their software stack.