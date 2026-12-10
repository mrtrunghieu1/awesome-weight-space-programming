# Contributing

This list is narrow on purpose. It covers **weight-space programming (WSP)** only, not the wider field of weight-space learning. A short list of relevant work is better than a long list of related work.

## Scope: the definition used here

> **Weight-space programming** is the ability of a general-purpose language model or reasoning agent to directly inspect, interpret, construct, modify or repair the numerical parameters of a neural network to get a desired behaviour, without relying on conventional gradient-based training of the target network.

The definition follows [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) (Takehi, Teoh, Zhang, Khattab, November 2026). Two points from that post matter for inclusion:

- The programmer is a general-purpose model used as it is, not a model trained to read or write weights.
- The weights come from the model's own reasoning. Python, closed-form maths, forward passes and experimental feedback are tools for that reasoning, not a training loop.

## The test for a new entry

Answer these five questions from the primary source. All five must be "yes", except for the evaluation work described in the next section.

1. Does a language model directly access, interpret, construct or modify neural network parameters?
2. Does the language model decide the weight-space intervention?
3. Is the behaviour obtained through weight-space reasoning and not through conventional training?
4. Is WSP a substantive part of the work, not a side remark?
5. Does the source give enough method detail to check questions 1 to 4?

| Category | Meaning | In scope |
|---|---|---|
| Native WSP | The model reasons about the weights and outputs weight values or weight changes itself. | Yes |
| Tool-assisted WSP | The model uses code and analysis tools to inspect weights and to apply an intervention that it decided. | Yes |
| Conventional optimisation | The model only starts or configures an optimiser, a search or a fitting routine that then finds the weights. | No |
| Learned weight generation | A separately trained model (hypernetwork, diffusion model, fine-tuned generator) predicts the weights. | No |

## Evaluation work that is also in scope

Work that directly evaluates WSP is in scope even when no language model edits weights in it:

- Benchmarks built to measure WSP.
- Replications, controlled experiments and negative results on published WSP claims.
- Baselines without a language model that are run against a published WSP result (for example a gradient baseline for a published weight edit).
- Theory, verification, security and reliability studies of WSP.

Negative results and critiques are welcome and are not ranked below positive results.

## Out of scope

Do not submit work whose main contribution is one of the following, unless it also passes the five-question test:

- Hypernetworks, fast weight programmers in the learned-memory sense, diffusion or flow models that generate weights, weight-space representation learning.
- Model editing algorithms such as ROME, MEMIT and MEND; task arithmetic; model merging, interpolation and soups.
- LoRA and other parameter-efficient fine-tuning; Text-to-LoRA and other trained adapter generators.
- Neural architecture search; gradient-based adaptation; generic gradient-free, evolutionary or random-search optimisation.
- Mechanistic interpretability without a language-model weight programmer; activation steering without a weight change.
- Prompt engineering, in-context learning, zero-shot and few-shot learning, test-time adaptation, cache-based adaptation.
- Classical statistical models written by a language model (regression coefficients, decision trees, priors).
- Neural compilation and hand-built networks where no language model programs the weights.

A paper is not in scope only because it uses the name "weight-space programming", cites the original post, or is a historical predecessor. The list has no "related work" or "predecessors" section.

## Evidence required in a pull request

In the pull request description, give:

1. The link to the primary source (arXiv record, proceedings page, project page or repository). Secondary write-ups and news articles are not accepted.
2. One or two sentences that say what the language model does to the weights, and what it is not allowed to do (training, gradients, search).
3. The location in the source that supports this (section, table or README heading).
4. For repositories and blog posts without a paper: the protocol, the results on held-out data, and the released logs or code. Demos without a documented method are not added.

Open the primary source before you submit. Do not add entries from memory.

## Format

Add one row to the table of the section that matches the main contribution of the work:

```markdown
| [Official Title](https://arxiv.org/abs/XXXX.XXXXX)<br>First Author, Second Author, Last Author | arXiv preprint, 2026-11-27 | One factual sentence on the WSP contribution and the main result. `tag` | [Code](https://github.com/owner/repo) · [Project](https://example.org) |
```

- **Title:** the official title, linked to the primary source. Use the arXiv abstract page (`/abs/`), not the PDF.
- **Authors:** up to three names, then "et al.".
- **Venue / type:** the peer-reviewed venue and year if the work is published. Otherwise use `arXiv preprint`, `Blog post`, `Project page` or `Repository`. Add the date of first public release as YYYY-MM-DD (the first arXiv version for a preprint), or YYYY-MM if the day is not known.
- **Contribution:** say what was done and what was found, with numbers where possible. Do not write "explores" or "proposes a novel framework".
- **Tags:** use the tags from the README legend for capabilities outside the section (`read`, `write`, `edit`, `self-edit`, `negative`, `non-LLM control`, and so on).
- **Links:** only official code and project links that the source itself gives. Leave the cell with a dash if there are none.
- **Order:** newest first by that date in every section, except Foundational Works, which is oldest first.
- After you add or remove a row, update the entry count and the "last updated" date at the top of the README.

## Duplicates and new versions

- One work has one row. A paper, its project page, its code and its demo share that row.
- If a preprint is later published, keep the row, change the venue cell to the published venue, and keep the arXiv link.
- If a blog post or repository later becomes a paper, replace the row with the paper and keep the earlier material as a link.
- A work that fits several sections goes in the section of its main contribution. Use tags for the rest.

## How entries are classified

- **Peer-reviewed publication:** the venue cell names the venue. Workshop papers are marked as workshop papers.
- **Preprint:** `arXiv preprint`. Most of this list is preprints. The list does not claim that they are peer-reviewed.
- **Independent experiment:** a blog post, project page or repository with a documented method and released evidence.
- **Replication or critique:** goes in "Replications, Controls and Critiques" if its main purpose is to test an earlier WSP claim.
- **Withdrawn or self-flagged work:** if the authors withdraw a paper or state that its results are not reliable, the entry is removed.

## Removal

Open an issue if you think an entry does not pass the test above. Give the reason and the evidence from the primary source. Entries are removed when the evidence supports it.

## Licence

By contributing, you agree that your contribution is released under the repository licence, [CC0 1.0](LICENSE).
