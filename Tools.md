Tools
1. analyze_and_log_mistakes
Purpose

Analyzes the user's transcript and identifies:

Grammatical errors
Vocabulary errors
Pronunciation errors
Structured Output

The tool uses the TranscriptAnalysis Pydantic schema to enforce a structured analysis result.

Mistake Categorization

The analysis prompt instructs the LLM to identify specific linguistic categories rather than broad categories.

For example:

Subject-Verb Agreement
Past Perfect Tense

instead of:

Grammar
Database State Management

Mistakes are stored in the SQLite database.

For each detected mistake, the tool:

Searches for an existing mistake belonging to the same user and the same category.
If a matching mistake exists, increments its count.
Updates error_text and correction with the most recent occurrence.
If no matching mistake exists, creates a new database record.
Recurring Mistake Trigger

When a mistake reaches a count of 3 or more, the tool returns a CRITICAL flag to the agent.

2. design_lesson
Purpose

Generates personalized educational content for a recurring mistake.

Structured Output

The tool uses the Lesson Pydantic schema to enforce the structure of the generated lesson.

Lesson Content

Each lesson contains:

A short explanation of the grammar rule.
Exactly 5 multiple-choice questions (MCQs) based on the identified topic.
Return Value

The generated lesson is returned as a JSON string.

The JSON is passed back through the ReAct agent and is eventually intercepted by main.py so that the lesson can be served to the frontend UI.