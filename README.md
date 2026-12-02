# pi-harness

**Give coding agents a plan, a test, and a human to answer to.**

I wanted a coding workflow that could show what happened before calling a job
done. This harness gives [pi](https://github.com/earendil-works/pi-coding-agent)
a Lead, Planner, Developer, and Tester, with a human approval step before
implementation and a SQLite record of each stage.

**Plan → approve → build → test → review.**

An agent exiting cleanly isn't enough to mark a stage complete. The harness
checks that the stage recorded its work. Writing back to an external tracker
is optional and gated separately.

[Install](HANDBOOK.md#install) · [Read the security notes first](HANDBOOK.md#security-posture--read-before-you-install) · [See how it works](HANDBOOK.md#how-it-fits-together)

The installer updates or installs pi and copies extensions into your local pi
config. Read the handbook before running it against an existing setup. This
is a workflow gate, not a sandbox for running untrusted code.

[MIT license](LICENSE)
