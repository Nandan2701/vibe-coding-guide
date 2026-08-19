# Step 05: The Design

> "Aesthetics matter. If you do not define the visual vibe, your app will look like a generic admin panel from 2012."

This step is owned by the **UI/UX Designer Agent**. 

Before generating any frontend code, you must define the global design tokens (colors, fonts, borders, interactions). This ensures that every component the AI generates looks consistent and premium.

## How to use this folder
1. Copy the prompt inside `design-template.md`.
2. Open a chat with your AI, using the **UI/UX Persona** (`ux-prompt.md`).
3. Paste the prompt, attach your `prd.md`, and replace the bracketed text with your desired vibe (e.g., "Like Airbnb" or "Dark Mode Neon").
4. The UX Agent will generate a `design.md` file. Save this to your project's `/Intelligence` folder.

## The Fatal Mistakes to Avoid
1. **"Make it pop":** Vague instructions confuse the AI. Give it specific references to real companies (Apple, Stripe, Linear).
2. **Ignoring Contrast:** Force the AI to respect accessibility (a11y) rules. Light gray text on a white background is unacceptable.
3. **Forgetting States:** Do not just design the "ideal" state. You must define what happens on hover, active clicks, loading states, and error states (red).
