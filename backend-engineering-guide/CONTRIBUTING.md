# Contributing

Thanks for taking the time to improve this guide. Corrections, clarifications, and additions are all welcome.

## What I'm actively looking for

- **Typos, broken links, outdated command flags.** Open a PR directly — no issue needed.
- **Technical mistakes.** If something is wrong, outdated, or misleading, please open an issue or PR. Include a citation (docs link, paper, benchmark) if the topic is contested.
- **Missing-but-important nuance.** If a chapter skips a trade-off that matters in practice, suggest an addition. Keep it short — the guide deliberately avoids becoming exhaustive.
- **Clearer examples.** Small, self-contained code snippets that illustrate a concept better than the current one.
- **Translations.** Translating whole chapters into other languages is fair game under CC BY 4.0. Please open an issue first so work isn't duplicated.

## What I'm cautious about

- **Framework-specific tutorials.** The guide is intentionally language-agnostic. Code examples choose whichever language most clearly shows the idea, not a specific ecosystem.
- **Expanding into distributed-systems theory.** Each chapter is sized to be read in 20-40 minutes. Massive expansions will usually be declined with a "this belongs in a separate resource" note.
- **Style rewrites.** The prose voice is deliberate. Tightening, correcting, and clarifying is great; rephrasing for its own sake generally isn't.

## How to submit a change

1. **Fork and branch.** Branch name like `fix/typo-part-12`, `clarify/idempotency-examples`, `add/pgbouncer-pool-modes`.
2. **Keep the diff focused.** One conceptual change per PR, even if it's across two files.
3. **Match the existing style.**
   - Sentence-case headings (`## Error handling`, not `## Error Handling`).
   - Code fences with a language tag (` ```python `, ` ```go `).
   - No emojis in headings or prose.
   - Wrap prose paragraphs naturally; don't hard-wrap at 80 columns.
   - Keep cross-references as relative links: `[Part 12](./part-12-caching.md)`.
4. **Run a quick check** before submitting:
   - Search for any new `./part-XX-*.md` links and confirm the target exists.
   - Confirm any new anchor links (`#some-heading`) match an actual heading (GitHub lowercases and replaces spaces with hyphens).
5. **Open the PR** with a brief description of what changed and why. Link to the source (docs, paper, issue) if you're correcting a technical claim.

## Content guidelines

- **Prefer "why" over "what".** Anyone can look up what `SELECT ... FOR UPDATE` does. The value is explaining when and why you'd use it.
- **Show, then generalize.** Concrete example first, principle second.
- **Call out trade-offs.** Almost every recommendation has one. Name it.
- **Link once, link sparingly.** If a concept is covered in another part, one cross-reference is enough — no need to repeat it every time.

## Licensing

By submitting a contribution, you agree to license your contribution under the same terms as the rest of the repository: **CC BY 4.0** for prose and **MIT** for code snippets. See [LICENSE](./LICENSE).

## Conduct

Be decent. Disagree with the idea, not the person. That's it.
