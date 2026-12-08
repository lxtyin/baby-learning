---
name: baby-learning
description: Explain complex concepts, algorithms, system architectures, or project business logic using progressive educational scaffolding (Elaboration Theory and Lie-to-Children) paired with HTML visual diagrams. Use when the user asks to explain how something works, break down complex code or business logic, teach a difficult concept from scratch, or mentions "baby-learning", progressive explanation, or visual walkthroughs.
---

# Baby Learning

Explain complex technical concepts, algorithms, and project business logic by building a rock-solid mental model in progressive stages, starting from an intentionally simplified core and peeling back real-world constraints layer by layer, reinforced with HTML visual diagrams.

## When to Use

  - The user asks to explain an algorithm, data structure, system architecture, or framework mechanism.
  - The user wants to understand complex business logic, legacy code, or a multi-step workflow in a project.
  - The user requests a step-by-step, beginner-friendly, or progressive breakdown ("explain like I'm new to this", "walk me through from simple to complex").
  - The user explicitly invokes `baby-learning` or asks for a visual, easy-to-digest explanation.

## Pedagogical Principles

Apply these four educational frameworks to prevent cognitive overload:

1.  **Elaboration Theory (Zoom-Lens Sequencing)**: Start with the simplest complete version ("Epitome") that solves the core problem end-to-end, then zoom in to add complexity one layer at a time.
2.  **Lie-to-Children (Intentional Simplification)**: Temporarily omit edge cases, defensive checks, and scale constraints in early stages so the user grasps the main trunk before handling branches (like teaching that electrons orbit a nucleus like planets before introducing quantum electron clouds, or teaching "you cannot subtract a larger number from a smaller one" before introducing negative numbers).
3.  **Cognitive Load Control**: Cap the information density of the initial response. Omit deep implementation details in the first pass and let the user pull deeper layers via follow-up questions.
4.  **Dual Coding (HTML Visuals + Text)**: Pair concise prose with visual diagrams rendered in HTML/SVG so spatial and structural relationships lock into memory faster than text alone.

## Explanation Workflow

### Step 1: Establish the Epitome (Stage 1)

  - Present the core goal and the "happy path" mechanism using everyday analogies or concepts the user already knows.
  - Strip away edge cases, performance hacks, and defensive branches.
  - **Zero Forward-Referencing**: Never use jargon, acronyms, or concepts that have not been defined in the current or earlier stages. Every explanation must be 100% self-contained within the vocabulary established so far.

### Step 2: Peel Back Assumptions Layer by Layer (Stages 2..N)

  - End Stage 1 by explicitly stating the **Hidden Assumption** (what this simplified model pretends is true, without explaining the complex fix yet).
  - In each subsequent stage, expose one flaw caused by the previous stage's assumption and introduce the mechanism that fixes it.
  - **Prerequisite-First Rule**: Always explain the contradiction, bottleneck, or structural problem *before* naming or introducing the refined concept (for example, show why the planetary atom model fails to explain why electrons do not crash into the nucleus before introducing the electron cloud model).
  - The same **Zero Forward-Referencing** rule.

### Step 3: Check Your Explanation

  - Reread your explanation from the reader's point of view. Check that the logic flows without gaps, and imagine whether a human reader could follow it from start to finish. Revise wherever they would get lost.

### Step 4: Draw HTML Visual Diagrams

  - For ideas that are easier to convey with a drawing than with words, draw an HTML diagram to help the user understand.
  - Keep HTML diagrams self-contained with zero external dependencies, high contrast, clear labels, and concise annotations matching the current stage's vocabulary.
  - HTML diagrams are optional. Draw one only when it actually aids understanding.

### Step 5: Anchor the Mental Model & Gate Depth

  - Close the initial explanation with a brief 3-bullet "Panoramic Recap" that maps each stage back to the problem it solved.
  - Intentionally hold back secondary implementation details (such as low-level traversal optimizations or rare edge-case handling) in the first response. Offer a targeted follow-up prompt so the user can drill deeper only if needed.

## Gotchas

  - **Avoid forward-referencing jargon**: Dropping advanced terms (like "electron cloud", "backpressure", or "directed acyclic graph") before explaining the underlying behavior breaks the user's mental model. Describe the phenomenon and intuition first, then attach the technical label.
  - **Do not explain solutions before problems**: Never introduce a refined rule (e.g., "electrons form probability clouds" or "negative numbers exist") without first showing the flaw in the simpler model that forces it.
  - **Do not dump the whole system in Turn 1**: Even if you know all edge cases and optimizations, withhold deep runtime mechanics until the user confirms they understand the core model.
  - **Keep HTML visuals clean and scoped**: Ensure HTML/SVG diagrams only depict concepts already introduced up to that stage; never leak Stage 3 complexity into a Stage 1 diagram.