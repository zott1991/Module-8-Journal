# Module-8-Journal
Software design project for The Gaming Room's Draw It or Lose It application. Includes UML modeling, object-oriented architecture, design patterns, and recommendations for a cross-platform, web-based gaming system.
# Draw It or Lose It – Software Design Project

## Overview

This project focuses on designing a cross-platform, web-based version of *Draw It or Lose It*, a multiplayer drawing and guessing game originally developed for Android.

The project was completed as part of Southern New Hampshire University's CS 230: Operating Platforms course. The objective was to evaluate software architecture requirements and develop a design capable of supporting multiple operating systems, concurrent users, and centralized game management.

The design emphasizes object-oriented programming principles, reusable components, and architectural decisions that support scalability and maintainability.

## Project Objectives

- Design a software architecture for a cross-platform gaming application.
- Develop a UML class diagram illustrating application structure and relationships.
- Apply object-oriented programming principles, including inheritance, encapsulation, and polymorphism.
- Incorporate established design patterns to manage application behavior.
- Evaluate operating platforms for server-side and client-side development.
- Recommend appropriate approaches for storage, memory management, networking, and security.

## Architecture and Design

The proposed application uses a client-server architecture with a centralized game management service.

The primary components include:

| Component | Responsibility |
|---|---|
| Entity | Base class providing shared attributes and functionality. |
| Game | Represents an individual game instance and manages associated teams. |
| Team | Organizes players participating in a game. |
| Player | Represents individual participants. |
| GameService | Centralized service responsible for managing game instances. |

![UML Class Diagram](diagrams/UML-Class-Diagram.jpg)

### Object-Oriented Design Principles

The design incorporates three major object-oriented programming principles:

- **Inheritance:** Game, Team, and Player inherit shared attributes and functionality from the Entity superclass.
- **Encapsulation:** Class attributes are kept private and accessed through public methods.
- **Polymorphism:** Child classes can override inherited methods to provide specialized implementations.

### Design Patterns

Two design patterns are incorporated into the proposed architecture:

- **Singleton Pattern:** Ensures that only one instance of GameService exists in memory.
- **Iterator Pattern:** Supports searching through collections of games, teams, and players to locate existing objects and prevent duplicate names.

## Technology and Platform Recommendations

The project evaluates macOS, Linux, Windows, and mobile operating systems for hosting and accessing the application.

**Recommended Server Platform: Linux**

Linux was selected as the recommended hosting platform because of its flexibility, performance, scalability, and low licensing costs.

The proposed architecture also considers:

- Java and the Java Virtual Machine (JVM).
- PostgreSQL for relational database management.
- TCP/IP and HTTPS for network communication.
- REST APIs for application requests.
- WebSockets for real-time game updates.
- Linux process and memory management.
- Authentication, authorization, and encryption.

## UML Class Diagram

The UML class diagram illustrates the relationships between GameService, Entity, Game, Team, and Player.

It demonstrates the inheritance structure and associations used to organize games, teams, and players.

## Repository Contents

- `README.md` – Project overview and architectural summary.
- `CS 230 Project Software Design.pdf` – Completed software design documentation.

## Skills Demonstrated

- Software Architecture and Design
- Object-Oriented Programming Concepts
- UML Class Modeling
- Design Patterns
- Operating System Evaluation
- Client-Server Architecture
- Distributed Systems
- Database Architecture
- Memory Management
- Network Communication
- Application Security

## Author

Zachary Otto

Software Engineering Student  
Southern New Hampshire University
