New to this? Do these in order, skipping any you already have.

1. Python 3.8 or later. Skip if `python --version` prints 3.8 or later; otherwise see [Install Python](Install-Python).
2. Git, to clone it. Skip if `git --version` prints a version; otherwise see [Install Git](Install-Git), or use a release zip.
3. context-health itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```sh
git clone https://github.com/m4bwav/context-health.git
python context-health/skills/context-health/ctxhealth.py install --agent all
```

Clone it somewhere permanent: the hooks point at that folder. Restart your agents afterwards. On Windows, `py -3` works in place of `python`.

## A first check

```sh
python context-health/skills/context-health/ctxhealth.py version
```

```text
1.5.1
```

That output is from Windows 11 on 2026-12-06. Then run `doctor` to see what `install` wrote, and `status` for the newest session's size. Or ask the agent: "how big is this session?"
