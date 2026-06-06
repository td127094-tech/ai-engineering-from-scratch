# Phase 0: Setup & The "Scratch" Philosophy

**Phase:** 00 - Setup & Tooling
**Title:** Stop Calling APIs: Your AI Engineering Journey Starts Here
**Key Analogy:** The Dev Stack
**Final Artifact:** A ready-to-build AI dev environment

---

## 🕒 0:00-1:00 | ACT 1: THE HOOK
**[Visual: Fast-paced montage of the repo's 20-phase flowchart, flashing "Backprop from Scratch", "Transformers from Scratch", "Agents from Scratch"]**

**Voiceover:** "The AI industry is currently split into two groups. Group A copies and pastes API keys. Group B understands the math, the gradients, and the infrastructure. Group B is who gets hired when the easy problems are solved. Welcome to AI Engineering from Scratch."

**[Visual: Title Card - Phase 0: The Foundation]**

**Voiceover:** "Before we build a neural network, we need to build a workspace that can handle one. Today, we're setting up the 'Zero-Black-Box' environment."

---

## 🕒 1:00-2:30 | ACT 2: THE PAIN
**[Visual: A messy desktop with 15 different 'AI' folders, broken conda environments, and a 'ModuleNotFoundError: torch']**

**Voiceover:** "AI dev isn't like web dev. You aren't just managing dependencies; you're managing hardware. If your CUDA paths are wrong or your Python environments are overlapping, you'll spend more time debugging your OS than your model."

**[Visual: Screenshot of a 500-line error trace from a Jupyter notebook]**

**Voiceover:** "Most tutorials tell you to 'just use Colab'. We aren't doing that. We're building on the metal, because you can't ship a production agent on a free notebook."

---

## 🕒 2:30-5:30 | ACT 3: THE INTUITION
**[Visual: Diagram showing the "AI Stack": Silicon -> Drivers -> Runtime -> Implementation -> Application]**

**Voiceover:** "Think of your AI environment as your 'Dev Stack'. Just like you wouldn't build a web app without understanding where the database lives, you shouldn't build an LLM without knowing how your GPU talks to your Python runtime."

**[Visual: The 'Rosetta Stone' Overlay]**
- **AI Term:** GPU Compute / CUDA
- **Dev Term:** Hardware Acceleration / Background Workers

**Voiceover:** "In this curriculum, we use a specific rhythm: Build It, Use It, Ship It. We use Python as our main language, but we'll dip into Rust and Julia when speed matters. The environment we're building today isn't just for this lesson—it's for the next 503."

---

## 🕒 5:30-9:30 | ACT 4: THE BUILD
**[Visual: Terminal - running `scripts/install_skills.py`]**

**Voiceover:** "We're starting with Phase 0. Twelve lessons that cover everything from Docker for AI to Linux internals. Here's our 'Secret Sauce': the Skills system."

**[Visual: Code Editor - `phases/00-setup-and-tooling/01-dev-environment/code/main.py`]**

**Voiceover:** "Instead of just installing libraries, we're setting up an Agent Workbench. We use a script to install 'Skills'—reusable markdown files that teach your AI assistants how to help you build."

**[Visual: High-speed recording of setting up a clean virtual env and running a basic torch smoke-test]**

**Voiceover:** "Notice we aren't using heavy frameworks yet. Just the stdlib and a few core math libraries. This is the 'Scratch' philosophy: keep the stack lean so there's nowhere for bugs to hide."

---

## 🕒 9:30-10:30 | ACT 5: THE PAYOFF
**[Visual: The user running `/find-your-level` in the terminal]**

**Voiceover:** "With Phase 0 done, your machine is now a certified AI lab. You're ready to start the 20-phase journey."

**[Visual: GitHub Repo - ROADMAP.md]**

**Voiceover:** "Head over to the repo. Run the `find-your-level` command to see where you should start. Star the repo to join 7,000 other engineers building AI from the ground up. In the next video, we tackle the math—but don't worry, we're treating it like a config file. See you in Phase 1."

**[Visual: Screen fades with GitHub URL]**
