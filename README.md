# qedseal-demo

A small TypeScript pricing library that shows the [QEDseal](https://github.com/zeroonething/qedseal)
GitHub Action at work. Every pull request gets:

- a **QEDseal check** that fails when the change weakens its evidence (a deleted assertion, a
  skipped test, a new `as any`) or a claim is refused,
- **one comment**, updated on every push, with a verdict badge, each changed function's tier and
  spec label (for example `T2/S1`), any weakening with file and line, and how to re-check it,
- a **receipt signed keylessly with Sigstore** for this repository's workflow, recorded in the
  Rekor transparency log.

The check is required on `main`, so a pull request that weakens evidence cannot be merged.

## The setup

- [`src/pricing.ts`](src/pricing.ts): three functions.
- [`src/pricing.qed.ts`](src/pricing.qed.ts): their fast-check properties (the spec).
- [`qedseal.config.json`](qedseal.config.json): written by `qedseal init --github`, which trusts
  receipts signed by [`.github/workflows/qedseal.yml`](.github/workflows/qedseal.yml).
- [`.github/workflows/qedseal.yml`](.github/workflows/qedseal.yml): checkout with full history,
  `npm ci`, then the action pinned to the commit of `v0.5.0` (this account requires actions pinned to a full commit SHA; elsewhere `uses: zeroonething/qedseal@v0` works).

The maintainer approves the spec and the Dafny model with `qedseal spec approve` in a terminal,
signed with the approval key `qedseal.config.json` trusts, so claims carry spec label `S3`. An
agent's draft, or a spec edited after approval, reads `S1`.

## T5 for clamp

`clamp` also has a Dafny model, [`src/pricing.qed.dfy`](src/pricing.qed.dfy), and the spec opts it in
to T5 with `t5: { clamp: ... }`. The action installs Dafny, Dafny proves the model meets its
contract, and QEDseal checks `clamp` returns the same results as the proven model on the
generated arguments. With the spec and the model approved by a human, the claim reads `T5/S3`.
The proof covers the model, and the differential test is what ties it to the shipped code. See
[T5 with Dafny](https://github.com/zeroonething/qedseal/blob/main/docs/dafny.md).

## Re-check a receipt

Download the `qedseal-*` artifact from a workflow run, then in a clone of this repository:

```sh
npm ci
npx qedseal verify qedseal-receipt.json
```

`qedseal verify` checks the Sigstore certificate, the Rekor entry and the signature, checks the
signer is the workflow `qedseal.config.json` trusts, and re-runs every claim in a clean checkout.

Licensed under Apache-2.0.
