# Learning Sandbox

A personal, long-running learning repository for practicing concepts across frontend, backend, and general programming foundations.

This repository is organized by ecosystem so each folder can be explored independently.

## Table Of Contents

- [Repository Map](#repository-map)
- [What This Repository Is For](#what-this-repository-is-for)
- [Folder Overview](#folder-overview)
- [Commit Convention For Learning](#commit-convention-for-learning)
- [Suggested Ways To Use This Sandbox](#suggested-ways-to-use-this-sandbox)
- [Learning Workflow](#learning-workflow)
- [Conventions](#conventions)
- [Quick Start](#quick-start)

## Repository Map

```mermaid
flowchart TD
    A[learning-sandbox] --> B[angular-playground]
    A --> C[csharp-playground]
    A --> D[django-playground]
    A --> E[python-playground]
    A --> F[react-playground]

    B --> B1[Angular apps and exercises]
    C --> C1[Language features and OOP]
    D --> D1[Django web projects]
    E --> E1[Python topic-based modules]
    F --> F1[React app patterns]
```

## What This Repository Is For

- Learning by building small to medium projects.
- Revisiting concepts through practical code examples.
- Tracking progress over time across different stacks.
- Keeping experiments in one place for future reference.

## Folder Overview

| Folder | Focus Area | Typical Content |
| --- | --- | --- |
| `angular-playground` | Angular framework concepts | Components, services, routing, state management, app-level architecture |
| `csharp-playground` | C# language and .NET practices | Classes/records, generics, LINQ, testing, exception handling |
| `django-playground` | Python web development with Django | Multi-app projects, models/views/templates, request flow |
| `python-playground` | Core and intermediate Python | Fundamentals, OOP, algorithms, API work, coding challenges |
| `react-playground` | React patterns and application development | Hooks, routing, state, PWA work, focused learning apps |

## Commit Convention For Learning

To track learning progress clearly, use this commit style:

`topic(concept): Commit message`

Examples:

- `django(authentication): Learnt how to use JWT in django`
- `angular(rxjs): Learnt state management in angular`
- `python(oop): Practiced inheritance and composition`
- `react(hooks): Learnt custom hooks with useEffect`
- `csharp(records): Explored immutability with record types`

For repository-wide work, use:

`core(concept): Commit message`

Example:

- `core(documentation): Updated root README`

### Available Topics In This Repository

- `angular`
- `csharp`
- `django`
- `python`
- `react`
- `core`

## Suggested Ways To Use This Sandbox

1. Pick one stack folder and start with its local README.
2. Run one project at a time and make small incremental changes.
3. Keep notes per project (what worked, what failed, what changed).
4. Compare old and new implementations to observe growth.

## Learning Workflow

```mermaid
flowchart LR
    A[Choose Concept] --> B[Open Relevant Folder]
    B --> C[Run Existing Project]
    C --> D[Experiment or Extend]
    D --> E[Capture Notes]
    E --> F[Commit with Meaningful Message]
    F --> G[Revisit Later for Review]
```

## Conventions

- Each major folder includes a README with project index and concept coverage.
- Most projects include their own local setup steps in project-level README files.
- Commit history can be used as a learning timeline.

## Quick Start

- Node/Angular/React projects: install dependencies with `npm install`, then run the project-specific start script.
- Python and Django projects: create a virtual environment, install dependencies, then run per-project commands.
- C# projects: open the relevant solution or project and run using .NET CLI or Visual Studio.

Refer to each folder README for more precise commands.
