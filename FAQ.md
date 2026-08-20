FAQ

**What makes Fluento different from a normal chatbot?**

A normal chatbot primarily responds to the current conversation. Fluento maintains learner memory and uses historical mistakes to adapt future learning.

**Is Fluento just a chatbot with voice?**

No. Voice is the interface. The key functionality is the agentic learning loop:

Analyze → Remember → Reason → Intervene → Adapt

**Why use an Agent?**

The agent decides when intervention is necessary and what the learner should practice based on historical evidence.

**Why not correct every mistake?**

Constant correction disrupts natural conversation. Fluento focuses on recurring or important weaknesses.

**Why store mistakes by category?**

Because the goal is to identify the underlying weakness rather than count identical sentences.

For example:

* "He go..."

* "She go..."

* "My brother go..."

should all contribute to:

Third-Person Singular

**Does Fluento replace a human English tutor?**

No. It is designed as an accessible practice and feedback tool, not a replacement for professional language instruction.

**Does Fluento require typing?**

No. The primary interaction is voice-based.

**Where is the Agentic AI?**

The agent uses reasoning and tools to:

* Analyze learner input.

* Query learner history.

* Identify recurring weaknesses.

* Decide whether intervention is needed.

* Generate targeted learning content.

**Why use SQLite?**

SQLite is sufficient for the MVP and keeps the architecture simple. A production system could move to PostgreSQL or another scalable database.

**What happens if the AI makes a mistake?**

LLM outputs should be validated before being stored or acted upon. Failed requests should trigger graceful fallbacks rather than breaking the application.

**Is Fluento production-ready?**

No. The current goal is an AI Engineering MVP demonstrating voice interaction, agentic reasoning, memory, personalization, and evaluation. Production deployment would require additional security, scalability, monitoring, and reliability work.