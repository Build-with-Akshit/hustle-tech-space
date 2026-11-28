# Introduction to Programming — Language Types & Memory Management

> **Video Walkthrough:** [Watch the full explanation on YouTube](https://youtu.be/NH1lSqF8dRY) (`https://youtu.be/NH1lSqF8dRY`)
>
> **Topic:** Programming Paradigms, Static vs Dynamic Typing, and Stack/Heap Memory Management (Java / OOP Fundamentals)
>
> [⬅️ Back to Repository Index](../../README.md)

---

## Table of Contents

- [1. Statically Typed vs Dynamically Typed Languages](#1-statically-typed-vs-dynamically-typed-languages)
- [2. 3 Types of Programming Languages](#2-3-types-of-programming-languages)
- [3. Hybrid Nature of Modern Languages](#3-hybrid-nature-of-modern-languages)
- [4. Memory Management](#4-memory-management)
- [References](#references)

---

## 1. Statically Typed vs Dynamically Typed Languages

> **Java is a statically typed language.**

| Feature | Statically Typed (e.g., Java) | Dynamically Typed (e.g., Python) |
|---------|-------------------------------|----------------------------------|
| **Type Checking** | Checked strictly at **compile time** | Checked at **runtime** |
| **Variable / Function Types** | Fixed / explicitly declared — not flexible to switch arbitrarily | Flexible — a variable can hold different types across lines |
| **Error Detection** | Type issues & edge cases caught early before running | Errors can surface later at runtime during execution |
| **Industry Usage** | Preferred in large codebases for reliability & safety | Great for rapid scripting and quick prototyping |

**Example (Dynamic Typing risk at runtime):**
```python
a = 10        # int
a = "Akshit"  # str (allowed dynamically)
# Performing an invalid operation between incompatible types later
# won't fail at compile time — it crashes at runtime.
```

---

## 2. 3 Types of Programming Languages

Over 700+ programming languages exist today, shaped by three major programming paradigms that evolved to solve real-world software problems cleanly:

- **Procedural Language:** Step-by-step well-structured statements, commands, and functions. You break a problem into smaller steps and execute them sequentially.
- **Functional Language:** Pure functions (original variable data modify nahi karte — naya output/instance return karte hain) aur first-class functions, jinko end mein ek main flow mein combine/call kiya jaata hai.
- **Object-Oriented Programming (OOP):**
  - Real-world entities ko directly code base mein mimic karne ka sabse clean tarika.
  - Har entity ke paas do cheezein hoti hain: **Features** (data members — e.g., a *Car* has a metallic body, white color, seats) aur **Behavior** (methods/functions — e.g., driving, taking fuel, emitting exhaust).
  - **Code + Data = Object**; **Class** ek blueprint / custom data type hai aur **Object** uska real instance.

---

## 3. Hybrid Nature of Modern Languages

Ek language ek se zyada programming paradigms support kar sakti hai taaki woh maximum real-world problems solve kar sake:

| Language | Supported Paradigms |
|----------|---------------------|
| **Java** | Procedural + Object-Oriented Programming (OOP) |
| **JavaScript / TypeScript** | Primarily Functional + Procedural + OOP support |
| **Python** | All three (Procedural + Functional + OOP) |

---

## 4. Memory Management

Under the hood, hardware stores and processes everything in `0`s and `1`s. At the Java runtime level, memory is organized into **Stack** and **Heap**:

<details open>
<summary><b>Memory Management</b></summary>
<dl>
<dd>

**Stack Memory :** stores reference variables & local primitive (built-in) (`int`, `char`, `boolean`)

&nbsp;&nbsp;&nbsp;&nbsp;<img src="./arrow-down.svg" align="middle" alt="down arrow" /> &nbsp;<i>variables point towards data</i>

**Heap Memory :** stores objects (actual data) (`String`, `array`, etc.)

<img src="./arrow-right.svg" align="center" alt="right arrow" /> &nbsp;<b>Garbage Collection</b> handles garbage automatically in Java

</dd>
</dl>
</details>

### Key Takeaways

- **Stack Memory:**
  - Stores small fixed-size primitive data types (`int`, `char`, `boolean`) directly along with their values.
  - For non-primitive / dynamic-size types (`String`, `array`, objects), Stack stores only the **reference variable** (pointer).
- **Heap Memory:**
  - Stores the **actual object data** whose size can vary dynamically.
- **Shared References:**
  - If two reference variables in Stack point to the same object in Heap and the object is modified through one reference, reading via the other reference reflects the **updated data** (both point to the same memory location).
- **Garbage Collection (GC):**
  - If an object in Heap no longer has any reference pointing to it (for example, `a` and `b` were pointing to `10` and both get reassigned to `20`, leaving `10` unreferenced), it becomes garbage.
  - **Java:** Automatically frees unreferenced memory via **Garbage Collection**.
  - **C / C++:** Developers handle memory management manually by explicitly freeing unused memory in code.

---

## References

- **Video Walkthrough:** [Introduction to Programming — Language Types & Memory Management](https://youtu.be/NH1lSqF8dRY) by **Akshit** ([YouTube @sanki_ceo](https://youtube.com/@sanki_ceo))
- **Lecture Source:** Introduction to Programming (Java & OOP Fundamentals) *(source lecture link referenced in video description)*
- **Notes by:** Akshit for [hustle-tech-space](../../README.md) ([YouTube @sanki_ceo](https://youtube.com/@sanki_ceo))
