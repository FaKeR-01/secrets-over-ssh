# Using a secrets manager over SSH without leaving secrets on the remote machine

How I run commands on my Windows desktop from my Mac when those commands need secrets from [Infisical](https://infisical.com/).

This is a write-up of a setup on my own machines. Names, IDs and paths are placeholders. I built it with help from AI tools (Claude and Claude Code). The code below is a simplified version of my private setup, so test it before relying on it.

## The problem

The Infisical CLI saves its login in the system keyring. On Windows that is Credential Manager, which my SSH session could not reach. Commands that worked at the desk failed over SSH.

The easy workarounds all leave a credential somewhere it should not be:

| Workaround | Problem |
| --- | --- |
| Save a long-lived token on the desktop | Anyone who can read the file can reuse it |
| Pass the token as an argument | It can show up in process lists, shell history and logs |
| Reuse my personal login | It has far more access than the task needs |

## The design

1. **Separate identity.** A machine identity exists only for this job. It has no organization access and a read-only role on one project.
2. **Long-term secret stays on the Mac.** The client secret is stored in the macOS Keychain and never sent to the desktop.
3. **Short-lived token per command.** The Mac requests a new token each time. It lasts 1 hour, with a 4 hour maximum.
4. **Token travels through stdin.** It goes through the encrypted SSH connection and is not placed in the command line.
5. **The client secret expires.** It has a 90-day lifetime, with a reminder to rotate it early.

```
Mac                                         Windows desktop
Keychain -> client secret
              |
              v
         Infisical login
              |
              v
         short-lived token -- SSH stdin --> wrapper script -> command
```

## Mac side

```zsh
#!/bin/zsh
set -euo pipefail

# Only allow known commands. SSH passes its arguments to a remote shell,
# so forwarding arbitrary input could run something unintended.
case "${1:-}" in
  status) REMOTE_CMD="status" ;;
  *) echo "usage: remote-run status" >&2; exit 2 ;;
esac

CLIENT_SECRET="$(security find-generic-password -s example-client-secret -w)"

TOKEN="$(INFISICAL_UNIVERSAL_AUTH_CLIENT_ID="YOUR_CLIENT_ID" \
  INFISICAL_UNIVERSAL_AUTH_CLIENT_SECRET="$CLIENT_SECRET" \
  infisical login --method=universal-auth --silent --plain)"
unset CLIENT_SECRET

printf '%s\n' "$TOKEN" | ssh desktop "python C:\\path\\to\\run_app.py --token-stdin $REMOTE_CMD"
```

`printf` is built into zsh, so the token does not become an argument to a separate process.

## Desktop side

```python
import os
import subprocess
import sys

PROJECT_ID = "YOUR_PROJECT_ID"
ALLOWED = {"status"}


def main():
    args = sys.argv[1:]
    if len(args) != 2 or args[0] != "--token-stdin" or args[1] not in ALLOWED:
        sys.exit("usage: run_app.py --token-stdin status")

    token = sys.stdin.readline().strip()
    if not token:
        sys.exit("No token received on stdin.")  # never print the token

    env = {**os.environ, "INFISICAL_TOKEN": token}
    result = subprocess.run(
        ["infisical", "run", "--projectId", PROJECT_ID, "--env", "dev",
         "--", sys.executable, "app.py", args[1]],
        env=env,
    )
    sys.exit(result.returncode)


if __name__ == "__main__":
    main()
```

## What to test

- The token never appears in process arguments or logs
- An empty token fails with a clear error that reveals nothing
- Unknown commands are rejected on both sides
- The normal local login still works

## What this does not protect against

- **A compromised Mac.** Malware running as me may be able to get the client secret.
- **A compromised desktop.** The token is in the process environment while the command runs, and so are the secrets it fetches.
- **Stolen tokens within their lifetime.** A token works until it expires, but it is read-only and limited to one project.

The goal is to limit the damage and duration of a leak, not to make one impossible.

## Rotation

1. Create a new client secret.
2. Test a login with it.
3. Save it to the Keychain only if the test passes.
4. Delete the old secret and confirm that commands still work.

## What I learned

- A login that works on the desktop may fail over SSH because the session cannot reach the same credential store.
- Moving a token out of the command line is a small change that closes an easy leak.
- Read-only access to one project matters more than any clever scripting around the token.
