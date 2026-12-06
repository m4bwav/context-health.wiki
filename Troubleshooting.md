Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `ctxhealth.py` starts.** The Python is older than 3.8. Install a newer one.
- **`No such file or directory` for `ctxhealth.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.
- **The hook line never appears.** Restart the agent after `install`, then run `python ctxhealth.py doctor`; it lists what was written and what is missing.
- **The hook fires twice.** Both the plugin and `install` are active. Keep one (the README prefers `install`).

## Git

- **`'git' is not recognized`** or **`git: command not found`.** Git is missing. See [Install Git](Install-Git), or use a release zip instead of `git clone`.
