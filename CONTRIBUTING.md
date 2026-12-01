# Contributing to TheDataEngineX

Thank you for your interest in contributing. This guide covers the
organization-wide process; each repository's own CONTRIBUTING.md
carries its repo-specific workflow and governs where the two differ.

## The process in brief

1. Work starts as an issue in the repository it belongs to.
   Delivery work is tracked on the organization's board,
   [TheDataEngineX - Delivery](https://github.com/orgs/TheDataEngineX/projects/3).
2. Work happens on a short-lived feature branch -
   `feature/<short-name>` - never directly on `main`.
3. Open a pull request into `main`. Say what changed, why, and how
   it was tested. Reference the issue it closes.
4. The project lead reviews; one approval is required. After merge,
   delete the feature branch.

## Ground rules

- **License**: Apache-2.0 across the organization (decision 0003
  in the dataenginex repository). Contributions are accepted under
  the Developer Certificate of Origin - sign off every commit with
  `git commit -s`. There is no CLA.
- **Decisions are recorded**: architecture, scope, and licensing
  decisions go into the decision log
  (`dataenginex/docs/decisions/`) as the next numbered record, in
  the same pull request as the change they explain.
- **One milestone at a time**: park new ideas in an issue or the
  decision log instead of expanding a branch.
- **Plain ASCII** in code and documentation.
- **Tests are the spec**: a change ships with the tests that prove
  it; for data work that means the golden, contract, property, and
  idempotency suites where they apply.

## Reporting bugs and suggesting features

- Check the repository's existing issues first.
- Bugs: include reproduction steps, expected vs. actual behavior,
  and your environment.
- Features: describe the problem being solved before the proposed
  solution, and name the pillar it serves - Clarity (data),
  Foresight (ML), or Action (AI).

## Security

Never open a public issue for a vulnerability. Follow
[SECURITY.md](SECURITY.md) instead.

## Community

Questions and ideas belong in the repository's issues or in
[GitHub Discussions](https://github.com/orgs/TheDataEngineX/discussions).
Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).
