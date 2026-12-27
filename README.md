# LLM Architecture Atlas

An interactive atlas of open-weight language-model architectures released in 2026, written for graduate students.

**Read it:** https://xserban.github.io/llm-atlas/

For each checkpoint the page draws the whole model from its published configuration: every kind of layer, in order,
with its attention and feed-forward parts opened, the key–value cache it stores, and the equations of each part.
Models can be compared side by side, and each idea has a short card that traces it to its origin paper.

## How it was made

- **Official sources only.** Every value comes from the model's own configuration and code, pinned to a fixed
  revision on Hugging Face, or from its paper or model card. Every figure on the page records where its value came from.
- **Checked before publishing.** A set of automated checks (the "gate") compares the page with the pinned sources,
  recomputes cache sizes and parameter counts, and checks that every card's equations cite a passage of their paper.
  The cards and the page were also reviewed independently, by other models and by hand.
- **Built as one file.** `index.html` is self-contained: no tracking, no external requests.

This repository holds only the published page. Each commit is one published version, tagged with its build date.

Corrections are welcome as issues.

## Licence

Text, figures and data on the page: CC BY 4.0 (see `LICENSE`). Bundled KaTeX and fonts keep their own licences
(see `NOTICE`).
