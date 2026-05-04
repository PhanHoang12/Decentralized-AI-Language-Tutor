# Decentralized AI Language Tutor & Certification System 🚀

This repository contains the core logic for a Multi-Agent E-learning platform that provides real-time language tutoring (TOEIC focus) and issues Soulbound Tokens (SBTs) on the blockchain for verifiable skill certification.

## 🏗 System Architecture
*   **Tutor Agent:** Handles real-time conversation and error correction.
*   **Evaluator Agent:** Quietly assesses the user's proficiency level.
*   **Smart Contract:** Mints SBTs upon reaching language milestones.

*(Currently migrating core LLM orchestration to MiMo V2.5 for context-window optimization and cost reduction).*

## 📂 Project Structure
- `/contracts` - Solidity smart contracts for SBT generation.
- `/agents` - Core prompts and orchestrator logic for Tutor and Evaluator.
- `/frontend` - React Native UI (Private Submodule).

**Note:** Core agent implementation is currently hidden pending the API migration. Only contract interfaces and system specs are public.
