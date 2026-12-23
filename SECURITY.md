# Security policy

## Report a vulnerability

Email **techsupport@memories.ai** with "Security" in the subject. Please do not
open a public issue for it.

Tell us:

- which skill or file is affected, and the commit or version you used
- the steps to reproduce it
- what someone could do with it

Do not send real screen history, transcripts, tokens or passwords. Made-up data
that shows the problem is enough.

## What this covers

- The skills, plugin manifests and scripts in this repository. Fixes land on
  `main`, and only the latest `main` is supported.
- The LUCI desktop app is closed source and lives elsewhere, but you can report
  problems in it to the same address.

## What these skills can read

The skills ask the LUCI app on your computer for your screen and meeting history,
and read and write notes under `~/.Life/`. Whatever the agent reads becomes part of
its context. If the agent runs on a cloud model, that text goes to the model's
provider. To keep it on your computer, use a local model.
