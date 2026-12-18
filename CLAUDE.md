# reflow-t962a, for Claude

Nelson's T-962A reflow oven, made reliable. Read `docs/REFLOW-OVEN.md`
before changing anything: it has the plan, and the safety rules.

- `firmware/controller/`: firmware for the controller board inside the
  oven (an LPC214x): the community replacement for the stock firmware
  (Unified Engineering's T-962-improvements, through Helmut Raiger's
  fork), brought in with its history. GPL-3, under its own `LICENSE`.

The repo grows slowly: a folder is added when work in it starts.

- Nelson is the author and committer of every commit (user.name "Nelson
  Gauthier", user.email "nelson.gauthier@gmail.com"); Claude's work gets
  a `Co-Authored-By: Claude <noreply@anthropic.com>` trailer, with the
  model's name.
- Feature branches; merge only on Nelson's word, fast-forward. Commit
  messages say why.
- Safety first (`docs/REFLOW-OVEN.md`, "Safety"):
  - Only the controller board switches the heater. What we add (our
    board, the program on the computer) measures, reports and sends
    requests; the controller decides, and keeps its own checks.
  - Losing the thermocouples is a latched panic: lamps off, fan on, an
    error shown, cleared only by cutting the power.
