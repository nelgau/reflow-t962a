# reflow-t962a, for Claude

Nelson's T-962A reflow oven, made reliable. Read `docs/REFLOW-OVEN.md`
before changing anything: it has the plan, and the safety rules.

- `firmware/controller/`: the oven's own firmware (LPC214x), brought in
  with its history. GPL-3, under its own `LICENSE`.

The repo grows slowly: a folder is added when work in it starts.

- Nelson is the author and committer of every commit (user.name "Nelson
  Gauthier", user.email "nelson.gauthier@gmail.com"); Claude's work gets
  a `Co-Authored-By: Claude <noreply@anthropic.com>` trailer, with the
  model's name.
- Feature branches; merge only on Nelson's word, fast-forward. Commit
  messages say why.
- Safety first: nothing we add can turn the heater on, and losing the
  thermocouples is a latched panic (`docs/REFLOW-OVEN.md`, "Safety").
