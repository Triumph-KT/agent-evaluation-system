# Problems faced and how they were solved

### 1. A fraction of a cent went past the refund limit
A refund of $25.004 was paid without approval against a $25 limit: the total was rounded before the limit check and the
unrounded amount was paid. Fix: an amount that is not in whole cents is refused. The attack is now a test that runs
with every change. Lesson: check the number that is acted on.

### 2. Two payments at once paid one order twice
Each payment looked for an earlier one before either was written; the existing test paid them one after the other.
Fix: payments into one folder happen one at a time, and a test now races them. The guard covers one computer only, and
the docs say so.

### 3. A cheaper model met the thresholds while refusing money owed
On the 30th day a cheaper model told a customer the return was too late, in 3 of 6 runs, and its full eval still met
the 90% bar (27 of 30). Fix: a zero-tolerance `max_wrongful_refusals` threshold, added before the held-out run, and the
earlier saved runs were regraded by code. Thresholds were not loosened or tuned afterwards.

### 4. An eval stopped at the API spending limit, then was reported as failing
19 of 110 runs broke when the account limit was reached, and the summary said the agent missed its thresholds with
every cost "not recorded". Fix: a broken run gives no verdict (unless a limit is already broken), totals leave out only
what a broken run never recorded, and paid runs check the remaining limit first. "It did not run" and "it failed" are
different results.

### 5. A fix for one case broke another
Rewording an instruction to cover a broken item made an agent request a refund an injured customer had not asked
for. Rerunning only the changed cases missed it; the full run caught it. Rule adopted: after any instruction change,
run every case.

### 6. The judge flagged what the agent had been told to say
In the first trial the judge listed three statements as unsupported; all came from the agent's own instructions. The
judge had not been shown them. Fix: the judge sees the instructions, and was checked on hand-written replies (6 of 6
graded correctly; six is a small sample, and the docs say so).

### 7. Passing runs hid invented statements
Replies passed while telling customers to sign in to an account the chat does not have, or offering an exception no rule
allows. Fix: those instructions were added to the agent and the cases, and flagged statements are read even when every
case passes. Lesson: a case only catches what it names.

### 8. The held-out cases had fallen behind
Four had nothing for code to check and two expected what a later decision forbids. Found before any run. Fix: updated
with the agent frozen, plus a test that checks their form.

### 9. Eight frameworks could not share one environment
CrewAI needs older library versions than the others. Fix: one environment and one program per framework. Also: each
framework used different answer lengths and retry counts (one retried an unreachable model for three minutes), so the
gateway now sets them from one settings file.

### 10. A framework would have received every secret
The tool server's settings were passed through the framework whole. Fix: only the client's own tokens are passed on, with
a test.

### 11. Security findings in the web apps, found by probing and fixed
The dashboard had no sign-in at first; the client app's session check did not require a client role; and the framework's
`/openapi.json` listed every address without sign-in. All three were fixed and covered by tests that try every address
the application lists.

### 12. A test depended on today's date
A made-up order passed its 30-day return window and a refund test failed. Fix: the test moves delivery dates to last
week. A related rule: a test must fail when it finds nothing to test (found after files moved and a test was silently
skipped).
