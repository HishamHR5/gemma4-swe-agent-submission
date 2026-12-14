# Gemma 4 SWE Agent (Kaggle submission)

My configuration for the **Google – Gemma 4 Developer Agent Competition** on Kaggle. The agent runs on Gemma 4 and fixes real GitHub issues in Python repositories: it finds the bug, edits the source code, checks the fix with a targeted test, and submits a patch.

This repo is **config-only**. The competition provides the agent runtime. My work is the system prompt, the tool set, the sampling settings and the evaluation budget.

## How the agent works

The system prompt (`prompts/system.md`) gives the agent a fixed 5-step procedure:

1. **Locate:** extract identifiers from the issue, then search with `find` and `grep`.
2. **Inspect:** read the code around the target function, and the imports of the file.
3. **Fix:** make the minimal edit with `edit_file`. Use `write_file` only for new files.
4. **Check:** compile the changed files, import the module, and run only the matching test.
5. **Submit:** review `git diff`, remove scratch files, and call `submit_patch`.

The prompt also has strict rules. For example: never submit an empty patch, never edit test files, and never run the full test suite.

## Files

| File | Purpose |
|---|---|
| `agent.yaml` | Model, tools, and links to the prompt and the sampling config |
| `prompts/system.md` | System prompt with the rules and the 5-step procedure |
| `configs/sampling.yaml` | Temperature 0.2, top-p 0.95, max 3,584 output tokens, thinking budget 1,024 |
| `eval_config.yaml` | Per-task budget: 30 turns, 60 tool calls, 5 minutes, 90 s command timeout |

## Model and tools

- **Model:** `gemma-4-e4b-it-qat-w4a16-ct`
- **Tools:** `run_command`, `read_file`, `edit_file`, `write_file`, `submit_patch`, `get_status`

## Author

Hisham R S · [LinkedIn](https://www.linkedin.com/in/hisham-rs/) · [GitHub](https://github.com/HishamHR5)
