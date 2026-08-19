# Step 03: The Tech Stack

> "If you do not lock in the Tech Stack, the AI will build your app using a chaotic soup of conflicting frameworks."

This step is owned by the **CTO Agent**. 

When building with AI, you must explicitly declare the frameworks, package managers, and databases you want to use. AI models are trained on historical data, meaning they perform best with **highly documented, stable, "boring" technologies**.

## How to use this folder
1. Copy the prompt inside `tech-stack-template.md`.
2. Open a chat with your AI, using the **CTO Persona** (`cto-prompt.md`).
3. Paste the prompt and attach your `prd.md` file.
4. The CTO Agent will generate a `tech-stack.md` file. Save this to your project's `/Intelligence` folder.

## The Fatal Mistakes to Avoid
1. **Bleeding Edge Tech:** Do not pick a framework released 2 months ago. The AI will hallucinate the syntax. Use Next.js, React, Node, etc.
2. **Framework Soup:** Never mix Vue, React, and Angular components in the same project.
3. **Forgetting Authentication:** If your PRD says "Users log in," your tech stack *must* specify how (e.g., Supabase Auth, Clerk).
