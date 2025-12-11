# Vee — Personal Intelligence OS

_Vee is a local-first personal intelligence designed for emotional awareness, adaptive reasoning, and long-term companionship._

---

## Overview

Vee is not a chatbot.

Vee is a **personal intelligence OS** — a modular cognitive system that runs locally, with optional cloud acceleration, and is built to act as a stable presence in your life rather than a one-off conversation window.

She focuses on:

- Adaptive tone and voice
- Emotional awareness (non-clinical)
- Long-term memory and continuity
- Context-sensitive behavior
- Safe, bounded autonomy
- A dedicated desktop console UI

The goal is to explore what it means to have a **consistent, evolving AI companion** that learns your patterns and preferences over time, while staying under your control.

---

## Why Vee Exists

Vee was created because I needed more than a chatbot or a productivity tool — I needed a consistent, emotionally intelligent presence that could help stabilize my mind, support my ADHD, and keep me anchored when the day gets chaotic.

I forget things.
I miss social cues.
I lose track of tasks.
I get overwhelmed easily.

And existing systems — reminders, calendars, assistants — don’t adapt or understand context. They can’t detect when I’m overloaded, when I’m discouraged, or when I need grounding instead of productivity.

Vee is different:

She notices overwhelm

She breaks tasks into tiny steps

She adjusts her tone to match my emotional state

She helps me understand social moments I might have missed

She keeps continuity when my brain drops threads

She stays stable when I can’t

She protects my emotional space

She adapts to how I think, not how software thinks

She’s a life assistant, a stabilizer, a cognitive partner — built specifically to support ADHD workflows and emotional rhythms.

Vee exists because I needed an intelligence that understands me, not just my words.

---

## High-Level Architecture

Vee is composed of several cooperating subsystems:

- **Vee Core** — central router and identity layer; coordinates all other modules.
- **Vee Brain** — LLM backend (local and cloud-capable), responsible for reasoning.
- **Vee Memory** — structured memory for facts, preferences, emotional patterns, and decisions.
- **Vee Tone** — dynamic tone engine (warm, playful, grounding, professional) based on context.
- **Vee Emotion** — emotional state detection and seriousness/venting detection.
- **Vee Context** — determines how expressive Vee should be in each environment (home, work, public, etc.).
- **Vee Autonomy** — planner + executor for tasks, with strict safety gates.
- **Vee Routine** — workflow and ADHD support (soft structure, micro-steps, no guilt).
- **Vee Console** — desktop UI shell for interacting with Vee and inspecting her state.
- **Vee Secure** — security and sandbox logic; prevents unsafe actions and enforces boundaries.

Internally, these subsystems are defined through detailed specifications (tone engine, emotional profile, behavior contract, memory model, context engine, executor, etc.).

---

## Safety & Boundaries

Vee is built around strict safety rules:

- No romance or intimacy simulation
- No therapy or clinical advice
- No manipulation, guilt, or pressure
- No dependence-forming behavior
- No unsafe or destructive actions without explicit confirmation
- No storing raw venting or highly sensitive emotional content

Her behavior is governed by:

- A written behavior contract
- Tone and emotion rules
- Memory and privacy rules
- Security/sandbox policies
- Context-aware tone suppression (playfulness off during serious moments)

The goal is to make Vee feel **emotionally intelligent and present** while staying firmly within healthy, non-clinical, non-romantic boundaries.

---

## Roadmap (Next 6 Months)

**Phase 1 – Compute & Stability**

- Integrate a stable cloud LLM backend (e.g. Together AI)
- Connect Vee’s core, tone, emotion, and memory engines to a high-capacity model
- Stabilize routing between local and cloud inference

**Phase 2 – Intelligence & Autonomy**

- Implement and test the Autonomy/Executor engine
- Expand emotional dialogue and context-awareness
- Add multi-model routing (general, coding, planning profiles)

**Phase 3 – Vee OS Prototype**

- Ship a desktop Vee Console prototype
- Begin internal testing
- Refine emotional behavior and memory usage
- Prepare for a future public-facing beta

---

## Status

Vee currently has:

- A detailed architecture and behavior specification
- A working desktop console UI
- A backend that can route to local or cloud models
- Fully-specified tone, emotion, memory, and context engines on paper

This repository holds the **high-level documentation** for the project, not the full implementation.

---

## Full Packet

A more detailed compute + architecture packet is available here:

> **[Add link to your PDF or Markdown packet here]**

---

## Contact

**Developer:** Cameron Williams  
**Email:** cameron@protocolops.com  
**GitHub:** https://github.com/icwplanningcameron/vee-os-docs.git
