# Phase 4: Computer Vision (From Pixels to Understanding)

**Phase:** 04 - Computer Vision
**Title:** How Computers See: Building Vision AI from Scratch
**Key Analogy:** Image Parsers / Filters
**Final Artifact:** A YOLO-style Object Detector

---

## 🕒 0:00-1:00 | ACT 1: THE HOOK
**[Visual: A live video feed with bounding boxes flashing over objects: "Person", "Coffee Cup", "Laptop".]**

**Voiceover:** "To a computer, a beautiful sunset isn't a picture—it's a massive 3D array of integers. Converting those numbers into 'Understanding' is the goal of Computer Vision. Today, we're building the eyes of the AI—from basic pixel math to real-time object detection."

**[Visual: Title Card - Phase 4: The Vision]**

**Voiceover:** "We're going to build the algorithms that power everything from Face ID to self-driving cars."

---

## 🕒 1:00-2:30 | ACT 2: THE PAIN
**[Visual: A zoomed-in view of pixels. They look like a messy grid of numbers.]**

**Voiceover:** "The problem with standard 'Deep Learning' is that it's blind to space. If you just flatten an image into a list of numbers, you lose the 'Context'. The network can't see that these 10 pixels form an eye and those 10 form a mouth."

**[Visual: A 'Convolution' operation failing on a blurry image.]**

**Voiceover:** "If you don't understand how filters work, you're just throwing data at a wall and hoping it sticks. You'll never be able to optimize for edge devices or real-time performance."

---

## 🕒 2:30-5:30 | ACT 3: THE INTUITION
**[Visual: A Photoshop-style 'Blur' or 'Sharpen' filter sliding over an image.]**

**Voiceover:** "Think of a Convolution as an **Image Parser**. Just like you'd parse a string to find a keyword, a Convolutional layer 'parses' an image to find a feature—like an edge, a curve, or a texture."

**[Visual: The 'Rosetta Stone' Overlay]**
- **AI Term:** Convolutional Kernel
- **Dev Term:** Sliding Window Filter
- **AI Term:** Pooling
- **Dev Term:** Data Compression / Downsampling

**Voiceover:** "We're just sliding a small grid of numbers over the image. If the grid matches the pattern (like a vertical line), the output is high. It's a massive, parallelized 'Find and Replace' for visual patterns."

---

## 🕒 5:30-9:30 | ACT 4: THE BUILD
**[Visual: Code Editor - `phases/04-computer-vision/02-convolutions-from-scratch/code/main.py`]**

**Voiceover:** "Let's build a Convolution from scratch. No `torch.nn`. Just NumPy and loops."

**[Visual: Highlighting the nested loops that perform the sliding window operation.]**

**Voiceover:** "See this? It's just three nested loops. We're multiplying the kernel by the image patch and summing it up. This is exactly what your GPU is doing, just millions of times faster."

**[Visual: Transition to a high-level YOLO implementation in `phases/04-computer-vision/06-object-detection-yolo/`.]**

**Voiceover:** "Once we understand the 'Build It' version, we move to 'Use It'. We're implementing a YOLO detector. We're taking those basic filters and stacking them into a deep architecture that can 'Understand' a whole scene in milliseconds."

---

## 🕒 9:30-10:30 | ACT 5: THE PAYOFF
**[Visual: Demo of the 'Vision Pipeline' artifact detecting objects in a webcam feed.]**

**Voiceover:** "Phase 4 is a beast. 28 lessons covering everything from Pixels to Stable Diffusion and World Models. You'll finish with a portfolio of vision tools you actually understand."

**[Visual: GitHub Repo - Phase 4 folder]**

**Voiceover:** "Grab the YOLO implementation and the Convolution labs at the link below. Star the repo to unlock the next 16 phases. In Phase 5, we tackle language—and the bridge to LLMs. See you there."

**[Visual: Screen fades with GitHub URL]**
