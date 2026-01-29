---
title: Java Evolution Guide
description: Master modern Java from version 8 to 25 with visual examples
---

# :fontawesome-brands-java: Java Evolution Guide

## Master Modern Java: From 8 to 25

A visual, scannable reference for **developers**, **tech leads**, and **architects** preparing for interviews or modernizing codebases.

[Get Started :material-arrow-right:](versions/index.md){ .md-button .md-button--primary }
[Quick Reference :material-file-document:](interview/quick-reference.md){ .md-button }

---

## Java LTS Timeline

```mermaid
timeline
    title Java LTS Evolution
    section Foundation
        2014 : Java 8 LTS
             : Lambda Expressions
             : Stream API
             : Optional
    section Modernization
        2018 : Java 11 LTS
             : var keyword
             : HTTP Client
             : New String methods
    section Type Safety
        2021 : Java 17 LTS
             : Sealed Classes
             : Records
             : Pattern Matching
    section Concurrency Revolution
        2023 : Java 21 LTS
             : Virtual Threads
             : Pattern Switch
             : Record Patterns
    section Refinements
        2025 : Java 25 LTS
             : Primitive Patterns
             : Scoped Values
             : Compact Files
```

---

## Quick Navigation

<div class="grid cards" markdown>

-   :material-numeric-8-circle:{ .lg .middle } **Java 8**

    ---

    The foundation: Lambdas, Streams, Optional

    [:octicons-arrow-right-24: Explore](versions/java-8.md)

-   :material-numeric-1-circle:{ .lg .middle }:material-numeric-1-circle:{ .lg .middle } **Java 11**

    ---

    Modernization: var, HTTP Client, convenience methods

    [:octicons-arrow-right-24: Explore](versions/java-11.md)

-   :material-numeric-1-circle:{ .lg .middle }:material-numeric-7-circle:{ .lg .middle } **Java 17**

    ---

    Type Safety: Records, Sealed Classes, Pattern Matching

    [:octicons-arrow-right-24: Explore](versions/java-17.md)

-   :material-numeric-2-circle:{ .lg .middle }:material-numeric-1-circle:{ .lg .middle } **Java 21**

    ---

    Revolution: Virtual Threads, complete Pattern Matching

    [:octicons-arrow-right-24: Explore](versions/java-21.md)

-   :material-numeric-2-circle:{ .lg .middle }:material-numeric-5-circle:{ .lg .middle } **Java 25**

    ---

    Refinements: Primitive patterns, Scoped Values

    [:octicons-arrow-right-24: Explore](versions/java-25.md)

</div>

---

## Version Comparison Matrix

| Feature | Java 8 | Java 11 | Java 17 | Java 21 | Java 25 |
|---------|:------:|:-------:|:-------:|:-------:|:-------:|
| Lambda Expressions | :material-check: | :material-check: | :material-check: | :material-check: | :material-check: |
| Stream API | :material-check: | :material-check: | :material-check: | :material-check: | :material-check: |
| var keyword | :material-close: | :material-check: | :material-check: | :material-check: | :material-check: |
| HTTP Client | :material-close: | :material-check: | :material-check: | :material-check: | :material-check: |
| Records | :material-close: | :material-close: | :material-check: | :material-check: | :material-check: |
| Sealed Classes | :material-close: | :material-close: | :material-check: | :material-check: | :material-check: |
| Pattern Matching instanceof | :material-close: | :material-close: | :material-check: | :material-check: | :material-check: |
| Text Blocks | :material-close: | :material-close: | :material-check: | :material-check: | :material-check: |
| Virtual Threads | :material-close: | :material-close: | :material-close: | :material-check: | :material-check: |
| Pattern Matching switch | :material-close: | :material-close: | :material-close: | :material-check: | :material-check: |
| Sequenced Collections | :material-close: | :material-close: | :material-close: | :material-check: | :material-check: |
| Primitive Patterns | :material-close: | :material-close: | :material-close: | :material-close: | :material-check: |
| Scoped Values | :material-close: | :material-close: | :material-close: | :material-close: | :material-check: |

---

## Why This Guide?

!!! success "For Interviews"
    Quickly scan before/after examples to articulate Java evolution clearly.

!!! info "For Architects"
    Understand feature implications for migration and modernization decisions.

!!! tip "For Developers"
    Copy-paste modern patterns directly into your codebase.

---

*[LTS]: Long-Term Support
*[JEP]: JDK Enhancement Proposal
