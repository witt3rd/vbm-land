# Contributing

Thank you for looking. A short, honest note about how this repository works.

## Who lands changes

**Only the owner lands changes on `main`.** The repository lands directly, with its own lander (`.land/land-direct`): no pull request is ever merged in the GitHub sense. That is the tool's own model (README, section 1), not a lack of interest in your work.

**Outside contributions are welcome**: open an issue, or a pull request from a fork. The owner reads it, and if the change is accepted it lands through the lander as a commit (your authorship is kept where the change is applied as is; otherwise the commit says where it came from). A pull request is therefore a proposal, and may be closed with the change landed separately.

## Pull requests and the gate

- Nothing runs after the push: there is no CI and no watchdog. The gate for landing is Tier 1, run before the push by the lander on the rebased combination; the full suite runs on the release candidate (`LAND_RC_CMD`, `land-release --rc`) before a release, by a person's explicit act, never by a workflow of ours.
- Run the checks yourself: `tests/run.sh` (the lints, then every `tests/test_*.sh`; about half a minute; needs bash 4+, git 2.30+, `flock`, `timeout`, `jq`, `python3`, `ps`, `ssh-keygen`). It is the same gate the lander runs.

## What a good change looks like

- Small: at most about 150 changed lines under `bin/`, `lib/` and `scripts/`, one idea per commit.
- Conventional Commits subjects (`feat(land): ...`, `fix(red): ...`, `docs: ...`, `test: ...`).
- A test for the behaviour; a refusal gets a negative test (nothing reached the remote).
- Files under `bin/`, `lib/` and `scripts/` are gate-defining: state the intended invariant and the behavior it supersedes before changing the implementation. Preserve existing protections and justify every changed expectation against the contract. Demonstrate a permitted case, a forbidden case and a mutation that reinstates the defect. Run the complete suite including mutation tests through the accepted lander. Missing evidence or a failed check blocks acceptance; changing a test to match the candidate is not evidence. Retain the release acceptance and soak requirements. This is a contributor obligation, not a claim that every step is mechanically enforced. No separate owner judgment of correctness is required; publication permissions are unchanged.
- An interface change (a `land.conf` key, an exit code, the JSON last line, a hook or marker name) needs a CHANGELOG line, and is a minor release if additive and a major one otherwise.
- No private names, hosts or local paths anywhere (`tests/lint.sh` refuses them).
- Releases are made only by the maintainer, signed with the release key ([docs/signing.md](docs/signing.md)). Do not edit `MANIFEST.sha256` by hand: `bin/land-manifest` regenerates it.

## Licence

By submitting a contribution you agree that it is licensed under the Apache License 2.0, as the rest of the project (section 5 of the licence).

## Security

Report vulnerabilities privately: [SECURITY.md](SECURITY.md).
