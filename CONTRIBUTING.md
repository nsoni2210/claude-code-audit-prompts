# Contributing

Thanks for helping. These prompts get better every time someone runs them on a real codebase and tells us what they missed.

## Good contributions

- **A new prompt** for a stack or area that isn't covered yet (Supabase, Postgres, Next.js App Router, Django, Rails, React Native, Stripe, AWS Lambda, accessibility).
- **A new check** inside an existing prompt, with one line on the real bug it would have caught.
- **A false positive or miss** you saw when you ran a prompt, with what the agent said and what was true.
- **Clearer wording.** If a phase confused the agent, show the output and propose the fix.

## Rules every prompt follows

1. Read-only until the user approves fixes.
2. A hard stop after the inventory phase.
3. `file:line` evidence for every finding, and UNKNOWN when the agent can't see the code.
4. P0 / P1 / P2 with the definitions in the README.
5. No vendor lock-in in the core text. Put stack-specific checks in clearly labelled sections.

## How to send a change

1. Fork the repo and create a branch.
2. Edit or add a file in `commands/`. The file name becomes the slash command.
3. Add your prompt to the table in `README.md`.
4. Open a pull request that says what you changed and, if you can, what happened when you ran it.

Small, focused pull requests are easiest to review. Please don't paste private code, secrets or customer data into issues or pull requests.

## Code of conduct

Be kind and assume good faith. This project follows the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
