# Contributing to Ragless Document Knowledge Base

Thanks for helping improve this project.

1. Open a focused issue or pull request describing the problem and expected result.
2. Work on a separate branch; keep functional and documentation changes easy to review.
3. Run the documented checks before opening the PR.

```bash
python -m pip install -r requirements.txt
python -m pytest -q tests/test_kb.py
```

The existing tests use temporary knowledge bases and synthetic fixtures. Keep the `.github/skills` and `.cursor/skills` harnesses aligned when changing shared behavior. The larger retrieval benchmark is optional.

Use a small synthetic or public, redistributable example in reports. Do not commit credentials, private source documents, local configuration, generated model weights, or unrelated artifacts. For a proposed new dependency or resource, explain its purpose and license.

Describe the check you ran, include its output or a reproducible command, and disclose untested paths. Tests should not require live credentials or expensive model training in routine CI. Update documentation when a user-facing behavior changes.
