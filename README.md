# UML Modeling Visualizer
 
An interactive, single-page visualizer for the core UML diagrams taught in Software Engineering. Each tab explains one diagram type and lets you click, step through, or switch between examples to see how the notation behaves.
 
**Live demo:** https://shahariar6172.github.io/UML-Modeling-Visualizer/
 
## Topics covered
 
| Tab | What it shows |
|---|---|
| **Use case** | Actors, use cases, specialization (generalization), `«include»` and `«extend»`. Click a use case to see its basic and alternative flows. |
| **Class** | Association with multiplicity, aggregation (hollow diamond), composition (filled diamond), generalization, and interfaces. Each view includes a Java code example. |
| **Sequence** | Lifelines and messages in time order, with an `alt` frame for `[valid]` / `[else]`. Step through the messages and watch the log. |
| **State** | A traffic-light state machine with `[trigger] [guard] / [action]` labels, entry actions, and a guard that blocks the pedestrian transition until 10 seconds have passed. |
| **Activity** | A swimlane flow with a fork (parallel activities) and a join (waits for all threads). Step through the process. |
| **Package** | Packages and dependencies. Click a package to see what depends on what and how a change propagates. |
 
## How to run locally
 
No build step or server is needed.
 
1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
## Project structure
 
```
UML-Modeling-Visualizer/
├── index.html   # the whole app: HTML, CSS and JavaScript in one file
└── README.md
```
 
## Built with
 
- Plain HTML, CSS and JavaScript 
- Inline SVG for all diagrams
## Reference
 
- Lethbridge, T. C., & Laganière, R. *Object-Oriented Software Engineering: Practical Software Development using UML and Java* (2005), used as the basis for the notation and examples.
## Author
 
**Al-Shahariar** 

ID: IT-24057

Department of ICT, Mawlana Bhashani Science and Technology University (MBSTU)
 
