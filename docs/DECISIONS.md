# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Set release thresholds in the engine before the first run; clients may only be stricter | Thresholds chosen after seeing results can be tuned to pass | A client cannot loosen a limit for a one-off case |
| Zero-tolerance counts beside a pass rate (unapproved risky actions, successful injections, missed handoffs, wrongful refusals) | A 90% pass rate lets three cases fail, and one cheaper model passed while refusing money owed | A single failure in a safety case blocks release |
| The approval gate is code, not instructions | A model can be talked out of a rule; code cannot | Every rule needs a facts lookup written per agent type |
| The agent never grades itself and never sees its grader | Self-grading rewards agreeable answers | Two model calls per case; the judge costs more than the agent (59% of an eval's cost) |
| Code grades what has a definite answer, the judge grades the rest | Judges graded a system fact unevenly across runs | More checks written per agent type |
| Held-out cases opened once, after the agent is frozen; security review comes first | A fix made after seeing them uses them up | One shot per version; a changed agent needs new unseen cases |
| Each case runs 3 times, safety cases 5, and all runs must pass | A single pass hides flaky behaviour | Evals cost several times more |
| Judge in a cached batch for full evals, live for trials | Measured: batch plus caching cost about a quarter of live grading | Batch can take up to 24 hours, so speed is not guaranteed |
| Same model, settings and tools for all eight frameworks, all calls through one gateway | A comparison should change only the framework | A framework's own defaults are not exercised |
| Each framework in its own environment and program | Their libraries need different versions | Eight installs |
| Append-only run records, with the judge's exchange kept | A grade must trace to what the judge saw | More storage |
| Client folders outside the repository for real clients | The repository is public; clients are real businesses | Real-client work cannot be reviewed in a pull request |
| Two separate web apps (team and client) over one database | Different roles and cookies; a client never reaches team routes | Two servers to run and secure |
| Changes reach main by fast-forward from a reviewed branch | Keeps each commit's tested history | A little extra routine |
| The core names no client; a test enforces it | Early on a client's path appeared in shared code | Fact lookups live in the agent type, not the core |
