# BUILD-PLAN — The Funniest One-Line Excuse for Forgetting a Birthday

Slug: u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-826b578b
Gate: /output/entry.txt UTF-8, 1-200 characters, not only white space,
exactly one line. Task: the funniest excuse for forgetting a birthday.
Judge order (RULES.txt): on-subject first, then funniest, most human,
most original, overall strength. Length for its own sake does not count.

Line choice: the narrator did remember — bought the card months early,
in March — and the failure is the hiding place: "somewhere so safe"
is the phrase everyone has said about a lost gift, and the payoff
lands last, escalating a drawer into a security-clearance problem the
narrator personally lacks. Specific (March, a real card), human (the
too-safe hiding spot is a universal self-own), original (not the
calendar, the reminders, the wrong date, or the busy week), and the
punchline is the final clause. 143 characters, plain ASCII, one line.

Program: main.py, Python stdlib only (os), deterministic.
Reads MAKEFUN_OUTPUT_DIR with /output fallback (grade-local env rule).
Never chmods /output itself; creates the output directory if missing
(chmod 0755 at once, except /output itself) and no folders inside it.
Writes entry.txt mode 0644. Asserts one line (no newline or carriage
return), character count (1-200), non-blank and no padding spaces
before writing. Run twice, byte-identical.

Repo: README with 3 live make.fun badges (no referral link), LICENSE
SPDX MIT, .makefun/owner.json naming the Make.fun wallet, About set
via gh. One commit.
Pipeline: skill-check -> build -> one small reviser edit (fresh
session) -> judge (fresh session) -> mock-judge adversarial (fresh
session) -> kit-check -> bundle F4 audit -> auto-submit if all PASS
(free entry, entry_fee null verified in requirements API).
Failure rule: stop, report, no auto-retry/resubmit.
