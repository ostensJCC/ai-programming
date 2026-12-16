# Reflection — LLM Final Project

**Student Name:** Nicholas Oste
**GitHub Username:** ostensJCC
**Repository:** https://github.com/ostensJCC/ai-programming
**Semester:** Fall 2026

---

## Instructions

This reflection is the capstone of the entire course. It is worth 15% of your final project grade.

Before you begin writing, re-read the grading criteria:

| Criterion | Weight |
|-----------|--------|
| Addresses all four prompts thoroughly | 40% |
| Shows genuine synthesis (connects concepts, doesn't just restate) | 30% |
| Specific references to your own mission work | 20% |
| Writing quality (clear, organized, proofread) | 10% |

**Length:** 600–1,000 words total (approximately 150–250 words per prompt).

**Format:** Complete prose. No bullet points. No one-sentence answers.

**Honesty requirement:** If your honest answer to any prompt is "I don't think I learned anything here," write that—and then explain why. A thoughtful honest answer earns more credit than a polished non-answer.

---

## Prompt 1: The Black Box, Opened

In Lab 2, you built a Campus Resource Assistant where Gemini decided when to call a tool. At the time, that decision was a black box. Now you've built the internals of a language model yourself.

**Explain, in your own words, what was actually happening inside Gemini when it decided to call `get_campus_resource_info`.**

Which parts of the model you just built correspond to which parts of that decision-making process? Be specific about tokens, embeddings, attention, and next-token prediction.

### My Response

When calling get_campus_resource_info you are basically calling the instructions that store the info that you are trying access so wanting to know where the library is you call this function to pull up any and all info that you assigned to it. So how tokens work is they take the user's question placed in space according to their learned key words examples being campus services, schedules, locations, or specific policies. Attention helping the process of find the information that you look for so for an example if you are wanting info about the library like the hours or location it can help give you the library info without giving you all the info every single time connect with tokens to help get the information you want and need. The next token prediction works like this it calls get_campus_resource_info happens when the highest-probability next token is the start of a tool-call block or the get_campus_resource_info token/name rather than normal reply text example being sure, the, etc.

---

## Prompt 2: From One Dataset to Another

The lerabyte video trained on Grimm's Fairy Tales. You trained on Tiny Shakespeare. The code transferred; the results differed.

**What does this teach you about the difference between understanding a principle and memorizing a procedure?**

Give one concrete moment from your missions where you had to apply a concept rather than copy a step.

### My Response

For a procedure it is like following a recipe step by step creating tokens, build batches, run the forward or backward pass, etc. The code and mechanics stay the same regardless of what text flows through them. As for the principle means knowing why changing an input or condition alters the outcome. A language model doesn't learn writing from the training loop itself it learns the statistical structure, vocabulary, etc of whatever data distribution you feed it. When you swap Grimm's Fairy Tales for Tiny Shakespeare, the procedure transfers cleanly, but the learned distribution shifts to a more old English tone with dramatic words which makes the text look and sound different when read it. One mission in the final project mission 2 had me do this with getting this exact output: " thought, my lord, to have learn'd his h" "thought, my lord, to have learn'd his he". This showing change in what be a simple sentace turned into shakespear like writting.

---

## Prompt 3: AI Code, Revisited

In Lab 4, we discussed SlopCodeBench and the idea that AI-generated code erodes and becomes verbose. You've now worked through seven missions of transformer code—some of which you may have written yourself, or prompted an AI to write.

**Reflect on the code quality of what you built.**

Did you notice any "erosion" or verbosity in the code you worked with? Where would a developer's understanding have caught a problem that a test runner might miss? What does this tell you about the relationship between understanding code and trusting it?

### My Response

Although I never fully finished lab 4 due to some issues that I never was able to resolve I did still get information from it and was able to complete the missions for the final I have both wrote code, and had AI help me write code for difficult parts that I was struggling with. When making code it is better to write it yourself as you will understand it and it might help if you run into issues down the line. However there sometimes that you might not know how to fix an issue and it cause your whole code to break so you turn to AI that can help solve the issue and make adjustments to make your code better. However it is not great to become depending on it for a few reasons like it might slow you down because you have to ask AI a lot, it can make mistakes that might affect your late work or what you are working on now. There should be a balance you should only use AI if it is your only option and you are stuck but make sure you learn from it so instead of a crutch you use it as a tool. I personally have used this way when developing the projects as I wanted to learn and improve what I know not what AI knows.

---

## Prompt 4: The Honest Limitation

Your trained model is not ChatGPT. It can't follow instructions. It can't hold a conversation. It generates Shakespeare-ish text that drifts into nonsense.

**Why is it still valuable to build something this small and limited?**

What did you learn that you could not have learned from using Gemini's API? Be honest—if the answer is "nothing," explain why.

### My Response

Once you have built this AI program even though it is limited and small it shows what you can do and change about how it operates. Even if drifts to nonsense it shows how some changes can make or break the entire process it allows you see how it works and experiment to change it's working for better or worse. I also learned that Gemini's API can be more complex which can lead to many issues some I experienced but it is more designed for a higher up making system like if you were working for a company or a business. There is still much I would need to learn to fully understand it but I have good grasp on the workings of it. This API will change over time especially as time goes on systems like this will continue evolving and becoming more popular for better or worse.

---

## Final Review Checklist

Before submitting, confirm:

- [x] All four prompts addressed
- [x] Total length is 600–1,000 words
- [x] Written in complete prose (no bullet points)
- [x] References specific moments from my missions
- [x] Connects to earlier labs (especially Lab 2 and Lab 4)
- [x] Proofread for clarity and correctness
- [x] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## The Question Behind the Reflection

The missions proved you could build a language model. This reflection proves something harder: that you understood what you built and why it matters.

Take the time to do it well.
