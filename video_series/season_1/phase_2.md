# Phase 2: ML Fundamentals (Logic without the Black Box)

**Phase:** 02 - ML Fundamentals
**Title:** Before Deep Learning: The Algorithms That Actually Run the World
**Key Analogy:** Logic Gates / If-Else Statements
**Final Artifact:** A "Linear Regression from Scratch" implementation

---

## 🕒 0:00-1:00 | ACT 1: THE HOOK
**[Visual: A collage of 'Old School' ML icons—Decision Trees, Support Vector Machines, K-Means Clustering.]**

**Voiceover:** "Everyone wants to build a GPT. But did you know that 80% of production AI in finance, healthcare, and logistics isn't a 'Neural Network'? It's Classical Machine Learning. It's faster, cheaper, and unlike LLMs, it can actually explain its own decisions."

**[Visual: Title Card - Phase 2: The Logic]**

**Voiceover:** "Today, we're building the 'Logic Gates' of AI. No black boxes—just pure, interpretable algorithms."

---

## 🕒 1:00-2:30 | ACT 2: THE PAIN
**[Visual: A complex neural network diagram with 100 million parameters vs. a simple line graph.]**

**Voiceover:** "Deep Learning is overkill for most problems. If you use a transformer to predict house prices, you're using a chainsaw to cut butter. It's slow, expensive, and impossible to debug when it goes wrong."

**[Visual: A 'Black Box' opening to reveal... nothing.]**

**Voiceover:** "If you can't explain why your model denied a loan or flagged a transaction, you haven't built a tool—you've built a liability."

---

## 🕒 2:30-5:30 | ACT 3: THE INTUITION
**[Visual: A scatter plot. A line slowly rotates to fit the dots.]**

**Voiceover:** "Think of Machine Learning as 'Automated If-Else Statements'. Instead of you writing `if price > 100:`, the algorithm looks at the data and writes the rule for you."

**[Visual: The 'Rosetta Stone' Overlay]**
- **AI Term:** Supervised Learning
- **Dev Term:** Unit Testing with Data
- **AI Term:** Feature Engineering
- **Dev Term:** Data Normalization / Schema Design

**Voiceover:** "In Phase 2, we treat data like a database schema. We're selecting the 'Features'—the columns that matter—and teaching the computer to find the pattern between them."

---

## 🕒 5:30-9:30 | ACT 4: THE BUILD
**[Visual: Code Editor - `phases/02-ml-fundamentals/02-linear-regression/code/main.py`]**

**Voiceover:** "Let's build a Linear Regression. No Scikit-Learn, no shortcuts. Just raw Python."

**[Visual: Highlighting the 'Loss' calculation and the 'Gradient' update loop]**

**Voiceover:** "Look at this loop. It's just a `while` loop. We calculate the error, and we nudge our 'Weights'—our configuration variables—until the error goes down. It's exactly like performance-tuning a database query."

**[Visual: Side-by-side comparison with the Scikit-Learn version]**

**Voiceover:** "Now look at the library version. One line. But because you wrote the 'Raw' version, you know that `model.fit()` is actually running that loop we just built."

---

## 🕒 9:30-10:30 | ACT 5: THE PAYOFF
**[Visual: Demo of an 'Anomaly Detector' skill running in the terminal]**

**Voiceover:** "We've shipped 18 lessons in this phase, from Decision Trees to Anomaly Detection. You now have a toolkit of 'Interpretive AI' that works on a standard laptop."

**[Visual: GitHub Repo - Phase 2 folder]**

**Voiceover:** "Grab the Linear Regression from scratch and the rest of the ML suite at the repo. Star it to support open-source education. In Phase 3, things get 'Deep'. We're taking these simple gates and stacking them into Neural Networks. See you there."

**[Visual: Screen fades with GitHub URL]**
