# Baby-learning

**English** | [简体中文](README.zh-CN.md)

This skill has an AI explain complex algorithms and system implementations, or write planning documents, the way we teach young children. It starts from a drastically simplified model and adds complexity step by step, guiding the user toward a clear and solid **mental model**.

The skill itself keeps no user state. The AI should learn the user's current level from what they say about themselves and from the context of the project.

## Usage
Taking Claude Code as an example, run this in your project directory:

```bash
git clone https://github.com/lxtyin/baby-learning.git .claude/skills/baby-learning
```

Example prompt:
```
Use baby-learning to explain UE5's Nanite system to me. Assume I understand simple static LOD.
```
Telling the AI what you already know lets it start the explanation from a more suitable point.


## Why this skill exists

Human programmers often find it **exhausting** to read technical reports and planning documents written by AI.

This is usually because the output is too dense and tries to cover everything. The reader has not yet built a solid mental model, and the AI is already explaining how the edge cases are handled.

**It is like introducing negative numbers to a child who has not yet figured out addition and subtraction.**

The skill has the AI teach according to the two theories below.

### Elaboration Theory
> Proposed by educational psychologist Charles Reigeluth in 1979. Its central metaphor is the "zoom lens".
>
> Core idea: when teaching a complex system, you cannot start from scattered details, and you cannot hand over a hollow abstract outline either. The first step must be an "epitome": the simplest version that drops every special case yet still works end to end and is meaningful as a whole.
>
> Going deeper: once the learner has a mental model of this epitome, add conditions, exceptions and edge cases one layer at a time, like adjusting the focus of a lens. After each new detail, zoom back out to the full picture and confirm where that detail sits in the whole.


### Lie-to-children
> The concept was introduced by mathematician Ian Stewart and biologist Jack Cohen. Elementary school teaches "you cannot subtract a larger number from a smaller one", middle school teaches negative numbers, and high school teaches complex numbers. Physics first teaches that "electrons orbit the nucleus like planets", then university overturns that with the electron cloud.
>
> Core idea: to build a solid initial mental model, being imprecise for a while, or even withholding the truth, is not just allowed but necessary. The brain cannot handle 20 exception branches at once before it has the concept of the main road.
