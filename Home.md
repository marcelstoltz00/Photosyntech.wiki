<p align="center">
  <img src="https://raw.githubusercontent.com/marcelstoltz00/Photosyntech/main/docs/images/photosyntech_logo.JPG" alt="PhotoSyntech Logo" width="200"/>
  <br>
  <h1 align="center">Photosyntech</h1>
  <h3 align="center">A C++ Plant Management System Demonstrating Design Patterns</h3>
</p>

<div align="center">

![Unit Tests](https://github.com/marcelstoltz00/Photosyntech/actions/workflows/cpp-tests.yml/badge.svg)
![Code Coverage](https://img.shields.io/badge/dynamic/json?url=https://gist.githubusercontent.com/marcelstoltz00/0498d898440eb443f768fdfd73d46c47/raw/coverage.json&query=message&label=coverage&color=brightgreen)

![GitHub issues](https://img.shields.io/github/issues/marcelstoltz00/Photosyntech)
![GitHub pull requests](https://img.shields.io/github/issues-pr/marcelstoltz00/Photosyntech)
![GitHub last commit](https://img.shields.io/github/last-commit/marcelstoltz00/Photosyntech)
![GitHub repo size](https://img.shields.io/github/repo-size/marcelstoltz00/Photosyntech)

</div>

<h3 align="center">
PhotoSyntech is a C++ plant management system demonstrating multiple design patterns, including growth and care simulation for various plant types.
</h3>

<div align="center">

[Project Website](https://github.com/marcelstoltz00/Photosyntech) | [Full Documentation](https://marcelstoltz00.github.io/Photosyntech/) | [View Design Patterns](https://github.com/marcelstoltz00/Photosyntech/tree/main/docs/design-patterns)

</div>

<h1 align="center">🪴 Features 🪴</h1>

- 🌱 **Plant Management:** Track and manage a virtual collection of plants.
- ☀️ **Growth Simulation:** Watch your plants grow, change, and react based on care routines.
- 🎨 **Design Pattern Showcase:** A practical C++ demonstration of multiple GoF design patterns.

<h1 align="center">🏛️ Design Patterns Used 🏛️</h1>

PhotoSyntech employs 12 different design patterns to create a modular, extensible, and efficient system. Below is a summary of the patterns used. For a more detailed explanation, please see the individual documentation files.

| Category     | Pattern                                                    | Responsibility                                                                                             |
| :----------- | :--------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------- |
| **Creational** | [[Builder]]             | Constructs complex plant objects step by step, separating construction from representation.                |
|              | [[Prototype]]           | Creates new plant objects by cloning existing instances, avoiding costly creation.                         |
|              | [[Singleton]]           | Ensures a single, global instance for shared resources like the main inventory and flyweight factories.    |
| **Structural** | [[Composite]]           | Treats individual plants and groups of plants uniformly in a hierarchical structure.                       |
|              | [[Decorator]]           | Dynamically adds new attributes and behaviors to plant objects without altering their structure.           |
|              | [[Facade]]                 | Provides a simplified, unified interface to the complex subsystems of the nursery.                         |
|              | [[Flyweight]]           | Minimizes memory usage by sharing common, immutable data (like strategies and seasons) among many objects. |
| **Behavioral** | [[Iterator]]             | Provides a standard way to traverse plant collections, with support for filtering (e.g., by season).       |
|              | [[Mediator]]             | Centralizes communication between staff and customers, reducing direct dependencies between them.          |
|              | [[Observer]]             | Notifies staff automatically when plants change state or require care.                                     |
|              | [[State]]                   | Manages a plant's lifecycle (Seed, Vegetative, Mature, Dead) by altering its behavior as its state changes.|
|              | [[Strategy]]             | Defines a family of interchangeable algorithms for plant care (e.g., watering, sun exposure).              |

<h1 align="center">🛠️ Technologies & Tools 🛠️</h1>
<div align="center">
  <img src="https://skillicons.dev/icons?i=cpp,git,github,githubactions,cmake,latex"/>
</div>

<h1 align="center">Demo Flow</h1>

_This section outlines a potential flow for demonstrating the Photosyntech system. It will guide through key features and design pattern applications._

<h1 align="center">UML Diagrams</h1>

*   [[System Class Diagram]]
*   [[State Diagram]]
*   [[Activity Diagram]]
*   [[Sequence Diagram]]
*   [[Object Diagram]]
*   [[Communication Diagram]]

<h1 align="center">More Information</h1>

### Visuals
*   [[Plant-Lifecycles|Plant Lifecycles]]

### Project Details
*   [[Getting Started]]
*   [[Build and Run]]
*   [[Team]]