# f5-prtarget-poc

Security research PoC (authorized bug-bounty research, Anthropic program).
Throwaway repo built solely to test one question with a real fork pull request:

With `on: pull_request_target`, a workflow that (a) consumes only
`github.event.pull_request.title` through an intermediate environment
variable - GitHub's own prescribed "safe" pattern for untrusted input - and
(b) never checks out or executes PR code, still hands a repo secret to the
Anthropic SDK's Workload Identity Federation exchange at a destination the
PR author chose.

Two workflows, one differential, same fork PR:

- `observe-pr.yml` (`pull_request`): control arm - GitHub withholds repo
  secrets from fork-triggered runs, so the identity token is ABSENT here.
  This is the privilege boundary between "PR author" and "secret holder",
  enforced by GitHub itself.
- `wif-exchange-prt.yml` (`pull_request_target`): experiment arm - the same
  secret IS delivered, the SDK exchanges it, and the exchange POST goes to
  the URL in the PR title.

The base repo lives under the `zahivault` org; the PR is opened from a fork
under `juanzahi`, so `head.repo.fork == true` and the fork-secrets rules
apply. All credential-shaped values are fabricated dummies stored as real
GitHub Actions secrets - no real credential is ever used.
