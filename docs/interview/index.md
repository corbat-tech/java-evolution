---
title: Interview Preparation
description: Quick reference and common questions for Java interviews
---

# Interview Preparation

Resources to help you prepare for Java interviews and quickly review key concepts.

## Available Resources

<div class="grid cards" markdown>

-   :material-file-document-outline:{ .lg .middle } **Quick Reference**

    ---

    One-page cheat sheet with all major features organized by version.

    [:octicons-arrow-right-24: View Cheat Sheet](quick-reference.md)

</div>

---

## Top Interview Topics by Version

### Java 8
- Lambda expressions and functional interfaces
- Stream API (intermediate vs terminal operations)
- Optional (proper usage, anti-patterns)
- Date/Time API (LocalDate vs ZonedDateTime)

### Java 11
- `var` keyword (when to use, when to avoid)
- HTTP Client API
- New String methods

### Java 17
- Records (vs classes, limitations)
- Sealed classes (with pattern matching)
- Pattern matching for instanceof
- Switch expressions

### Java 21
- Virtual Threads (vs platform threads, when to use)
- Pattern matching for switch
- Record patterns
- Sequenced Collections

### Java 25
- Primitive type patterns
- Flexible constructor bodies
- Scoped Values (vs ThreadLocal)

---

## Quick Tips

!!! tip "For Whiteboard Coding"
    - Use `var` to save time writing types
    - Prefer streams for collection processing
    - Use records for simple data holders
    - Show you know the latest features

!!! tip "For System Design"
    - Mention Virtual Threads for high-concurrency services
    - Discuss sealed classes for domain modeling
    - Reference pattern matching for cleaner conditionals
