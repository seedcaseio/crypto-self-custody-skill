# Contributing

Rules, decisions already made and the steps for a change are in `AGENTS.md`. They apply to people and to AI agents alike. This file explains how to test a change.

## Testing

`evals/scenarios.md` lists test conversations and the behaviour expected for each, including agents with file and browser access. Run the affected ones after any change. They can be checked by hand with any assistant that supports skills.

The automated runner currently uses the `claude` CLI (and your Claude plan). Runners for other agents are welcome:

```
python3 evals/run.py --models sonnet,haiku --runs 3
python3 evals/run.py --cases 01,20 --models haiku --runs 1
```

Each case runs in a temporary folder that contains only the skill and fake files. All secrets used are fake. Reports are written to `evals/results/`, which should not be committed.

Never include a real seed phrase, passphrase, key, share or amount in a test, an issue or a pull request.
