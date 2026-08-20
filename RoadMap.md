Roadmap: Fluento AI

This roadmap lists potential future improvements to Fluento AI while keeping the focus on its core Agentic AI and learning capabilities.


1. Agentic Fluency Evaluator — CEFR Tracking

Introduce a separate evaluator agent that analyzes conversation and mistake history.

Goal:

* Estimate the learner's CEFR level (A1–C2).

* Identify broader strengths and weaknesses.

* Generate a comprehensive fluency report.


2. Multi-User Authentication & Profiles

The current MVP uses user_id = 1.

Goal:

* Add user authentication, such as JWT.

* Maintain separate learner data for each user.

* Securely manage individual mistakes, progress, and lessons.


3. Spaced Repetition System

The current system triggers intervention after a mistake reaches the configured threshold.

Goal:

* Introduce spaced repetition.

* Revisit previously learned grammar concepts at appropriate intervals.

* Use the agent to generate future practice based on retention.


4. Multi-Language Support

The current implementation focuses on English.

Goal:

* Allow users to select different target languages.

* Adapt STT, TTS, agent prompts, mistake categories, and lessons to the selected language.


5. Real-Time Voice Streaming

The current system uses discrete HTTP requests for recording and processing.

Goal:

* Introduce WebSockets and streaming audio.

* Reduce response latency.

* Enable more natural real-time conversations and interruptions.