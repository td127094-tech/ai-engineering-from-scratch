# Phase 1: Math Foundations (Calculus/Algebra as Debugging)

**Phase:** 01 - Math Foundations
**Title:** Math for People Who Hate Math (But Love Code)
**Key Analogy:** Configuration Files
**Final Artifact:** A Python-based Autodiff engine

---

## 🕒 0:00-1:00 | ACT 1: THE HOOK
**[Visual: A complex LaTeX equation (e.g., The Chain Rule) on one side, and a simple 3-line Python function on the other.]**

**Voiceover:** "Does this look like Greek to you? Good, because it is. But if you can read a nested `if` statement or a recursive function, you already understand 90% of AI math. Today, we're turning 'Math' into 'Logic'—no textbook required."

**[Visual: Title Card - Phase 1: The Intuition]**

**Voiceover:** "We're building the foundation for every AI algorithm on earth: Linear Algebra and Calculus, explained through the lens of a software engineer."

---

## 🕒 1:00-2:30 | ACT 2: THE PAIN
**[Visual: A 'Value Error: shape mismatch (3,) and (2,)' in a terminal]**

**Voiceover:** "The #1 reason AI projects fail isn't bad ideas—it's shape mismatches. It's the AI equivalent of trying to shove a JSON object into an integer field. If you don't understand the 'shape' of your data, you'll spend your life fighting your compiler."

**[Visual: Confused developer looking at a Gradient Descent visualization]**

**Voiceover:** "Most people treat math like a magic spell. They type `model.fit()` and pray. When it fails, they have no idea why. We're going to change that."

---

## 🕒 2:30-5:30 | ACT 3: THE INTUITION
**[Visual: A 3D vector plot transforming into a Python list of lists]**

**Voiceover:** "Think of a Vector as a Typed Array. A Matrix? That's just a 2D Array or a DataFrame. And Calculus? Calculus is just the world's best debugger."

**[Visual: The 'Rosetta Stone' Overlay]**
- **AI Term:** Gradient
- **Dev Term:** Error Direction / Patch Note

**Voiceover:** "When we talk about 'Finding the Gradient', all we're really doing is asking the code: 'If I change this variable by 0.001, does the output get better or worse?' It's just a unit test for your variables."

---

## 🕒 5:30-9:30 | ACT 4: THE BUILD
**[Visual: Code Editor - `phases/01-math-foundations/05-chain-rule-and-autodiff/code/main.py`]**

**Voiceover:** "We aren't going to solve equations by hand. We're going to write an Autodiff engine—the logic that powers PyTorch and JAX."

**[Visual: Highlighting the `__add__` and `__mul__` overrides in a custom `Value` class]**

**Voiceover:** "Look at this. We're overriding Python operators so that every time we add or multiply numbers, the code 'remembers' how it got there. That's all 'Automatic Differentiation' is—a history log for math."

**[Visual: Running a test that calculates a complex derivative in 0.1 seconds]**

**Voiceover:** "By the time we're done with Phase 1, you won't see 'Linear Algebra'. You'll see a high-performance data transformation pipeline."

---

## 🕒 9:30-10:30 | ACT 5: THE PAYOFF
**[Visual: Demo of a 'Gradient Debugger' prompt created in the lesson]**

**Voiceover:** "We've turned math into a tool. We've even shipped a 'Gradient Debugger' prompt you can use to explain complex papers to yourself."

**[Visual: GitHub Repo - Phase 1 folder]**

**Voiceover:** "There are 22 lessons in this phase covering everything from Bayes' Theorem to SVD. Don't skip the foundation. Grab the code at the link below. In Phase 2, we use this math to build our first 'Learning' machines. See you there."

**[Visual: Screen fades with GitHub URL]**
