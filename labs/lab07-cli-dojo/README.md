# Lab 7 — CLI dojo
Pair: Alzhan (solo) · Started: 18:18 · Finished: 18:36

| # | Challenge | Command | Time |
|---|-----------|---------|------|
| 1 | Print the current folder | `cd` | 18:18 |
| 2 | Create `C:\dojo\a\b\c` in one command | `mkdir C:\dojo\a\b\c` | 18:19 |
| 3 | Write today’s date into `C:\dojo\info.txt` | `date /t > C:\dojo\info.txt` | 18:19 |
| 4 | Append computer name to file and print it | `hostname >> C:\dojo\info.txt & type C:\dojo\info.txt` | 18:19 |
| 5 | Print home folder and computer name from env vars | `echo %USERPROFILE% %COMPUTERNAME%` | 18:20 |
| 6 | List `.exe` files in System32 starting with `net` | `dir C:\Windows\System32\net*.exe` | 18:20 |
| 7 | Count `.dll` files in System32 (one number) | `dir /b C:\Windows\System32\*.dll \| find /c /v ""` | 18:20 |
| 8 | Show only IPv4 address and default gateway lines | `ipconfig \| findstr /i "IPv4 шлюз"` | 18:21 |
| 9 | Show the MAC address of network adapter | `getmac` | 18:22 |
| 10 | Ping default gateway exactly 2 times | `ping -n 2 fe80::cbb3:c833:baa4:308a%4` | 18:23 |
| 11 | Find IP of `ubuntu.com` and DNS server that answered | `nslookup ubuntu.com` | 18:24 |
| 12 | Show route to `8.8.8.8` without name lookups | `tracert -d 8.8.8.8` | 18:25 |
| 13 | Show which PID is listening on port 135 | `netstat -ano \| findstr :135` | 18:26 |
| 14 | Turn that PID into a program name in one command | `tasklist /fi "PID eq 1740"` | 18:27 |
| 15 | Start Notepad, then end it from the command line | `start notepad` / `taskkill /im notepad.exe /f` | 18:28 |
| 16 | List every `svchost.exe` with services inside it | `tasklist /svc /fi "imagename eq svchost.exe"` | 18:29 |
| 17 | List files in `C:\Windows\Logs` modified in last 7 days | `forfiles /p C:\Windows\Logs /s /d -7` | 18:30 |
| 18 | Show when this machine last booted — one line only | `systeminfo \| findstr /i "загрузки"` | 18:31 |
| 19 | Mirror `C:\dojo` to `C:\dojo-copy`, skip `*.txt`, write log | `robocopy C:\dojo C:\dojo-copy /mir /xf *.txt /log:C:\dojo\robocopy.log` | 18:32 |
| 20 | Check protected system files without repairing | `sfc /verifyonly` — *Result: no integrity violations found (all protected Windows system files are intact and uncorrupted).* | 18:35 |

## Read the help
- 17: `forfiles /?` — `/p` sets the starting path (`C:\Windows\Logs`), `/s` searches subdirectories recursively, and `/d -7` selects files modified within the last 7 days.
- 19: `robocopy /?` — `/mir` mirrors the directory tree, `/xf *.txt` excludes `.txt` files, and `/log:C:\dojo\robocopy.log` writes the operation status to a log file.

## Five hardest
`evidence/output-for-five-hardest.txt` — output of challenges 7, 13, 16, 17, and 18 collected via `>>` redirection in `cmd.exe`.

## What did not work the first time
- In challenge 14, running `tasklist /fi "PID eq <1740>"` with literal angle brackets caused a syntax error (`Ошибка: Фильтр поиска не опознан`); removing the brackets (`"PID eq 1740"`) resolved it.
- Because the Windows guest locale is Russian, `findstr` filters in challenges 8 and 18 needed localized keywords (`"IPv4 шлюз"` instead of `"IPv4 Gateway"`, and `"загрузки"` instead of `"Boot"`).
- In challenge 8, the active adapter displayed an IPv6 link-local default gateway (`fe80::cbb3:c833:baa4:308a%4`), which worked directly with `ping -n 2` in challenge 10.

## AI use
Gemini — used as a CLI reference to adapt `findstr` keywords for the Russian Windows locale and to format the final `README.md` table. All commands were executed directly in `cmd.exe` on the Windows guest.
