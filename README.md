## Lab Session 1 – Check Yourself

1. Two small commits are better because each commit represents a separate change. This makes the history easier to understand, review, and undo.

2. The main branch would remain unchanged. The greeting feature would not be included because its branch was never merged.

3. Jupyter notebooks are stored as JSON and contain code, outputs, and metadata. Changes to these elements can cause more merge conflicts than plain Python files.

## Lab Session 2 – Check Yourself

1. Running pip freeze without activating the virtual environment records packages from the system Python environment, including unnecessary libraries. This makes requirements.txt larger and less reliable.

2. pyproject.toml records allowed version ranges, while poetry.lock and requirements.txt record exact versions. The range excludes the next major version because it may introduce incompatible changes.

3. The new version should be 0.1.1 because a small bug fix increases only the patch version under semantic versioning.

