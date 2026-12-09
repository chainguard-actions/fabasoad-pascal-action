<!-- markdownlint-disable -->

# Hardening Report: fabasoad--pascal-action/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--pascal-action/v1.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

docker-entrypoint.sh writes the output of the compiled program to $GITHUB_OUTPUT without sanitising it: `echo "result=${result}" >> "$GITHUB_OUTPUT"`. The program's path comes from the untrusted `inputs.path` (passed as $1). If the output contains newlines, it can add extra key=value lines to the output file. The fix is to strip newlines first with `printf '%s' "$result" | tr -d '\n\r'`. If the output must keep several lines, write it between heredoc delimiters generated at random on each run (for example from /dev/urandom) instead.

Locations:

- `docker-entrypoint.sh:5`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In docker-entrypoint.sh, newlines are now stripped from the program's output (printf '%s' "$result" | tr -d '\n\r') before it is written to $GITHUB_OUTPUT. A newline in the output can no longer add extra key=value lines. The script stays POSIX sh, it keeps upstream's way of running the program, and the file is still executable. I chose single-line output because upstream's plain result= line could only ever hold one line anyway. Nothing was tested or run.

