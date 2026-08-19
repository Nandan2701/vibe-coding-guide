# Step 04: The Architecture

> "If the Tech Stack is the materials, the Architecture is the blueprint. If you let an AI code without a blueprint, it will build spaghetti."

This step is also owned by the **CTO Agent**. 

Once the Tech Stack is locked in, you need to define exactly how the data is structured and where the files will live.

## How to use this folder
1. Copy the prompt inside `architecture-template.md`.
2. Open a chat with your AI, using the **CTO Persona** (`cto-prompt.md`).
3. Paste the prompt and attach both your `prd.md` and `tech-stack.md`.
4. The CTO Agent will generate an `architecture.md` file. Save this to your project's `/Intelligence` folder.

## The Fatal Mistakes to Avoid
1. **Over-Engineering:** Do not build a massive microservices architecture for a simple MVP. The goal is speed to market.
2. **Ignoring the PRD:** The architecture must strictly support the User Stories in the PRD. If a feature isn't in the PRD, there shouldn't be a database table for it.
3. **Vague Relationships:** Saying "TimeLogs are connected to Users" is bad. Saying "TimeLogs have a foreign key `user_id` referencing `Users.id`" is correct. Be specific.
