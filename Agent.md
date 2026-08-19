Core Agent
Framework: LangGraph using create_react_agent
LLM: Google Gemini (gemini-3.5-flash-lite) via ChatGoogleGenerativeAI
Paradigm: ReAct (Reasoning and Acting) loop
Agent Workflow

The agent follows a strict three-step workflow defined by its system prompt.

1. Analyze

The agent must call analyze_and_log_mistakes on every conversation turn.

The tool analyzes the user's transcript and records detected mistakes.

2. Evaluate & Act

After receiving the analysis:

If a recurring mistake has reached a count of 3 or more, the agent must call design_lesson.
Otherwise, the agent continues the conversation without generating a lesson.
3. Respond & Enforce

The agent generates the conversational response.

If a lesson was generated:

The agent does not output the lesson content in its response.
The lesson is handled separately by the frontend.
The agent ends its conversational response with a question designed to make the user practice the grammar rule associated with the detected weakness.