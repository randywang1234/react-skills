# React Skills Agent

This project provides a set of agent-driven skills to assist with React development tasks.  
Each skill is triggered by detecting relevant keywords and refers to a dedicated guideline document for best practices and templates.

## How It Works

- The agent monitors for specific keywords in user requests.
- When a keyword is detected (e.g., "create React component"), the agent refers to the corresponding skill document (such as `react-ui-component-creator.md`) for instructions and templates.
- The system is designed to be extensible; new skills can be added by creating new guideline documents and updating the skill mapping in `agent.md`.

## Available Skills

- **React UI Component Creation**  
  See [`react-ui-component-creator.md`](./react-ui-component-creator.md) for details.

## Extending

To add new skills:
1. Create a new `.md` guideline file describing the new skill.
2. Add a bullet point to `agent.md` mapping the keyword to the new guideline.

---