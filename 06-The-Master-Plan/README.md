# Step 06: The Master Plan (`task.md`)

> "If the AI misses a crucial step here, the entire structure can break. It requires extreme care and high detailing."

You have defined your Team (01), your PRD (02), your Tech Stack (03), your Architecture (04), and your Design (05). 

Now, you must fuse them all together into a Master Plan. We call this the `task.md` file.

## How to Generate the Master Plan
This is the **most critical step** in Vibe Coding. Do not skip this.

1. Open a fresh chat in your AI IDE (like Cursor, Windsurf, or Antigravity).
2. Feed the AI the **Product Manager** AND **CTO** personas.
3. Upload all of your intelligence files (`prd.md`, `tech-stack.md`, `architecture.md`, `design.md`).
4. Give this exact prompt:
   > *"Read everything in the Intelligence files provided. Act as the Product Manager and CTO. Based on the architecture and PRD, create a `task.md` file with a highly detailed, sequential, step-by-step checklist to build this MVP from scratch. Break down every single component, database table setup, and API route."*
5. Save the output as `task.md` in your project root.

## Isolated Execution (The Golden Rule)
Once you have the `task.md` file, **you execute one task at a time.**

Do not say "Build the whole app."

Say:
> *"Act as the Frontend Developer. Look at Task 1 in `task.md` (Build the Login Page). Use the styling rules in `design.md`. Build ONLY Task 1."*

Check it off. Review it. Then move to Task 2. This is how you act as a true CEO, holding the AI accountable and building a production-ready application without getting lost in a maze of broken code.
