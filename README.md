# spec-kit-test

```bash
[vincent.lee@on-net spec-kit-test]$ uv tool install specify-cli --force --from git+https://github.com/vincentclee/spec-kit.git@fix/init-options-trailing-newline
Resolved 15 packages in 18ms
   Updating https://github.com/vincentclee/spec-kit.git (fix/init-options-trailing-newline)
⠼ Preparing packages... (0/1)
    Updated https://github.com/vincentclee/spec-kit.git (dd40b7ccbdb0aa2287df42d6b7cde39ab8a295a7)
      Built specify-cli @ git+https://github.com/vincentclee/spec-kit.git@dd40b7ccbdb0aa2287df42d6b7cde39ab8a295a7
Prepared 1 package in 14.97s
Uninstalled 1 package in 154ms
Installed 1 package in 6ms
 - specify-cli==0.12.14 (from git+https://github.com/github/spec-kit.git@690dc28356c5eb0399ef5ea6cf1879359879d6c6)
 + specify-cli==0.12.15.dev0 (from git+https://github.com/vincentclee/spec-kit.git@dd40b7ccbdb0aa2287df42d6b7cde39ab8a295a7)
Installed 1 executable: specify
[vincent.lee@on-net spec-kit-test]$ specify integration upgrade
⚠  10 shared infrastructure path(s) already exist and were not updated:
    .specify/scripts/bash/common.sh
    .specify/scripts/bash/setup-plan.sh
    .specify/scripts/bash/setup-tasks.sh
    .specify/scripts/bash/check-prerequisites.sh
    .specify/scripts/bash/create-new-feature.sh
    .specify/templates/constitution-template.md
    .specify/templates/checklist-template.md
    .specify/templates/tasks-template.md
    .specify/templates/spec-template.md
    .specify/templates/plan-template.md
To refresh shared infrastructure, run specify init --here --force or specify integration upgrade --force.
Upgrading integration: copilot
Updated execute permissions on 5 script(s) recursively

✓ Integration 'GitHub Copilot' upgraded successfully
[vincent.lee@on-net spec-kit-test]$ pre-commit run --all-files
check that executables have shebangs.....................................Passed
check yaml...............................................................Passed
fix end of files.........................................................Passed
trim trailing whitespace.................................................Passed
```
