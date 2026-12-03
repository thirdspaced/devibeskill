# De-vibe design guide

This is a set of design and interface copy rules you give to Claude, ChatGPT, Gemini, Cursor, or any AI site and app builder before you ask it to build. With the guide loaded, the first version comes back with one consistent design system, your real content, and buttons that work, instead of the look everyone now recognizes.

It's free. The current version is 1, from December 2026. Amanda Grutza created it for [how to talk to robots](https://www.talktorobots.org), a free AI literacy site. It's the design companion to the [LLM style and copy guide](https://github.com/thirdspaced/styleguideskill).

## What it fixes

Ask an AI tool for a landing page and the first draft usually has the same habits. There's a purple-to-blue gradient with a glowing orb behind the headline. There's a sparkle emoji in the badge, three feature cards in a row, and a testimonial from "Sarah P." with an AI-generated face. The headline could sell anything. The screenshot looks finished, and then the social icons link to "#," the mobile menu breaks, and nothing happens for three seconds after you click a button.

None of those choices is wrong on its own. The tell is the stack of defaults nobody chose, plus the unfinished behavior behind them.

The guide has the AI make the decisions first: what the product does, who it's for, the one action the page leads to, and a small system for spacing, type, color, corners, shadows, icons, and motion. It lists the common defaults with what to do instead. It also covers the parts a screenshot hides: loading, empty, and error states, forms, keyboard use, page titles, social previews, legal pages, and links that work. It ends with eight checks the AI runs on its own work before handing it back.

Here's an invented example, a hero section.

Before:

> ✨ AI-Powered
>
> **Supercharge your workflow**
>
> The all-in-one platform that helps teams work smarter, not harder.
>
> [Get started] [Learn more]

After:

> **Turn meeting notes into assigned tasks**
>
> Paste your notes or connect your calendar. Each action item gets an owner and a due date, then goes to your project tracker.
>
> [Try it with your last meeting]
>
> (a real screenshot of notes turning into tasks)

The guide is a design standard. It isn't an AI detector, and its list of tells isn't proof that someone used AI. Plenty of hand-built sites use Inter and three pricing tiers.

## Who it's for

It's for anyone who builds a website, landing page, or app with an AI tool and puts it in front of real people: founders, freelancers, teachers building classroom tools, small businesses, and developers who want the first draft closer to done. You don't need a design background. If you can attach a file to a chat or drop one into a project, you can use it.

## What's in the repo

| File | Use it for |
| --- | --- |
| [guides/devibe-design-guide.md](guides/devibe-design-guide.md) | The complete guide. Use this whenever your tool accepts a full file. |
| [prompts/devibe-short-prompt.md](prompts/devibe-short-prompt.md) | A version under 2,500 characters for builders with short instruction fields. |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version. |

## How to use it

1. Download the guide.
2. Fill in the Make it yours table near the top: what the product is, who uses it, the main action, three words for how it should feel, your colors and fonts, and the patterns you never want. Anything you leave blank falls back to the guide's defaults, and the AI asks before it invents a brand.
3. Put the file where your tool reads standing instructions:
   - **Chat tools.** Add it to a Claude Project, a ChatGPT Project or custom GPT, or a Gemini Gem.
   - **Coding agents.** Save it in your repo and point to it from the file your agent reads, such as `CLAUDE.md` for Claude Code, `AGENTS.md`, Cursor rules, or `.github/copilot-instructions.md`.
   - **Site and app builders.** Paste the short prompt into the project's knowledge or custom instructions field.
4. Start each task with one of the two instructions at the end of the guide: one for building, one for reviewing a site you already have. Fill in the brackets and add your notes, screenshots, and assets.
5. Click through the result yourself. The final pass catches patterns. It can't tell whether your testimonial is real or whether the link goes to the right page.

If you use Claude skills, the guide already has the header a skill needs. Put it in a folder named `devibe-design-guide`, rename the file `SKILL.md`, and add the folder as a skill.

## What the guide includes

- A Make it yours table for your product, audience, palette, type, and limits
- Rules for how the AI should work: decide first, ask instead of defaulting, use real content, look at the result
- One system for spacing, type, color, shape, depth, icons, and motion
- Layout rules and a table of common defaults with what to do instead
- Interface copy and tone, with before-and-after examples
- Proof and honesty rules: no invented testimonials, logos, or numbers
- Every state a component needs, plus app and dashboard patterns
- A ship checklist and an eight-check final pass
- Starter instructions for building and for reviewing

## Suggest a change

If you find a default the guide misses, or a rule that gets in the way of good design, [open an issue](https://github.com/thirdspaced/devibeskill/issues) with a screenshot (personal details removed) and the fix you'd suggest. A preference that's only yours belongs in your own Make it yours table.

## References

- Aftermark AI, [Vibe Coded Websites Report](https://docs.google.com/document/d/e/2PACX-1vTnLEdwSF1HPkuwOkuNneXGCaQAw5N2nnRf7cX_B4zuBLf2VTMi4Yh59gqS-eeVqYpa11iFQYmRjVBW/pub)
- no404, [30 reasons your website looks vibe-coded](https://www.no404.tr/en/blog/30-reasons-your-website-looks-vibe-coded)
- Luis Chavez-Mattos for MindStudio, [on keeping AI-built landing pages from looking vibecoded](https://www.mindstudio.ai/blog/avoid-vibecoded-landing-pages)

## License

The guide is under the MIT license, so you can copy it, adapt it, and put your name on your version. The full text is in [LICENSE](LICENSE).
