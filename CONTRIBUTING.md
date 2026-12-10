# Contributing

Thanks for helping! To add a paper, blog post or repository, open a pull request that adds one row to the README.

## What fits

A language model reads, writes or edits the weights of a neural network itself, without gradient training of that network. See [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) for the idea. Benchmarks, replications, critiques and negative results about WSP are welcome too.

Not a fit: hypernetworks and other trained weight generators, model merging, LoRA fine-tuning, ROME-style editing algorithms, plain optimisation or search, and prompting.

## How to add an entry

1. Pick the section that fits best.
2. Add the row by date, newest first.
3. In the pull request, link the paper and say in one sentence what the language model does to the weights.

```markdown
| [Paper Title](https://arxiv.org/abs/XXXX.XXXXX)<br>Author A, Author B, Author C | arXiv preprint, 2026-12-01 | One or two sentences: what the model does to the weights, and the main result. | [Code](https://github.com/owner/repo) |
```

- Link the arXiv abstract page (`/abs/`), not the PDF.
- List up to three authors, then "et al.".
- Use the date of the first public version. For a published paper, put the venue, for example `NeurIPS 2026`.
- Put `–` in the last column if there is no code or project page.

You don't need to update the entry count at the top; the maintainer does that. Not sure whether something fits? Open the pull request anyway, or open an issue.

## License

Contributions are released under [CC0 1.0](LICENSE).
