# Lab 08 — OverTheWire Bandit (Levels 0–12) & SSH Wrapper Script

## Overview
Completed levels `0` through `12` of the OverTheWire Bandit wargame via SSH (`bandit.labs.overthewire.org`, port `2220`) and built a reusable, `shellcheck`-clean Bash wrapper script (`scripts/bandit.sh`) to validate level arguments and automate SSH connections.

> **Security Note:** All discovered level passwords were stored strictly in a local file outside this repository (`chmod 600`) and are omitted from this documentation and all evidence logs.

---

## Level Progression Log (Levels 0–12)

| Transition | Exact Command(s) Used | Why It Worked |
| :--- | :--- | :--- |
| **0 → 1** | `cat readme` | Printed the contents of the plain-text `readme` file in the home directory containing the level 1 password. |
| **1 → 2** | `cat ./-` | Prefixing `-` with `./` prevented `cat` from interpreting the dashed filename as standard input (`stdin`). |
| **2 → 3** | `cat "./--spaces in this filename--"` | Quoting the filename and prefixing `./` prevented word-splitting on spaces and option parsing on leading `--`. |
| **3 → 4** | `ls -la inhere` <br> `cat inhere/...Hiding-From-You` | `ls -la` revealed dotfiles (hidden entries starting with `.`) inside `inhere`, allowing `cat` to read the hidden file. |
| **4 → 5** | `file inhere/*` <br> `cat inhere/-file07` | `file` inspected magic bytes across all files in `inhere` to identify the only human-readable `ASCII text` file (`-file07`). |
| **5 → 6** | `find inhere -type f -size 1033c ! -executable` <br> `cat <matched_file>` | `find` filtered regular files (`-type f`) with an exact byte size of `1033c` and non-executable permissions (`! -executable`). |
| **6 → 7** | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` <br> `cat <matched_file>` | Searched the entire filesystem by owner (`bandit7`), group (`bandit6`), and exact size (`33c`), redirecting permission errors (`stderr`) to `/dev/null`. |
| **7 → 8** | `grep "millionth" data.txt` | Filtered `data.txt` for the line matching the keyword `millionth` alongside the password. |
| **8 → 9** | `sort data.txt \| uniq -u` | `uniq -u` only detects adjacent duplicates, so `sort` grouped identical lines together first before isolating the single unique line. |
| **9 → 10** | `strings data.txt \| grep "==="` | `strings` extracted printable character sequences from binary data, and `grep` isolated the line preceded by `=` delimiters. |
| **10 → 11** | `base64 -d data.txt` | Decoded the Base64-encoded ASCII text in `data.txt` back to plaintext. |
| **11 → 12** | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | Translated alphabetic characters by 13 positions (`ROT13` substitution cipher) while preserving digits and symbols. |
| **12 → 13** | `cd "$(mktemp -d)" && cp ~/data.txt .` <br> `xxd -r data.txt > data.bin` <br> `file data.bin` (iteratively unpacked `gzip`, `bzip2`, and `tar` layers) <br> `cat data` | Reversed the hex dump into binary with `xxd -r`, then inspected each nested layer with `file` and decompressed with `gzip -d`, `bzip2 -d`, and `tar -xvf` until reaching the final plaintext file. |

---

## Wrapper Script (`scripts/bandit.sh`)

The script validates input arguments before invoking `ssh`:
1. **Argument count check:** Ensures exactly one positional argument is supplied (`$# -ne 1`); otherwise prints usage instructions to `stderr` (`>&2`) and exits with code `1`.
2. **Numeric format check:** Uses regex `^[0-9]+$` to reject empty strings, negative numbers, or non-numeric text, writing an error to `stderr` and exiting with code `1`.
3. **Range check:** Confirms the integer falls within valid Bandit levels (`0`–`34`).
4. **Execution:** Connects via `ssh "bandit${level}@bandit.labs.overthewire.org" -p 2220`.

---

## Evidence Files (`evidence/`)
* [`evidence/script-run-no-argument.txt`](evidence/script-run-no-argument.txt) — Captures stderr usage output and exit status `1` when `./scripts/bandit.sh` is invoked with no arguments.
* [`evidence/script-run-level-5.txt`](evidence/script-run-level-5.txt) — Terminal transcript demonstrating a successful SSH login to `bandit5` via `./scripts/bandit.sh 5` (with password input masked/omitted).
* [`evidence/shellcheck-clean.txt`](evidence/shellcheck-clean.txt) — Output of `shellcheck scripts/bandit.sh` confirming zero warnings or errors (exit status `0`).
