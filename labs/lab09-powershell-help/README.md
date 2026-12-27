# Lab 9 — The help-system scavenger hunt

**PowerShell version:** 7.7.1 (Core, `pwsh.exe`)  
**Evidence:** [evidence/help-session.txt](evidence/help-session.txt) · [evidence/cmd-equivalents.txt](evidence/cmd-equivalents.txt)

---

## Fifteen Questions

### Q1 — stop a service
**Answer:** `Stop-Service`. The parameter that stops a service even when other services depend on it is **`-Force`**.  
**Path:** `Get-Command -Verb Stop` -> `Get-Help Stop-Service -Parameter Force`

### Q2 — list folder contents and subfolders
**Answer:** `Get-ChildItem`. The parameter that makes it go into every subfolder is **`-Recurse`**.  
**Path:** `Get-Command -Noun ChildItem` -> `Get-Help Get-ChildItem -Parameter Recurse`

### Q3 — show hidden files
**Answer:** **`-Force`** shows hidden and system files. A second way on the FileSystem provider is **`-Attributes`** (e.g., `-Attributes Hidden` or `-Attributes !Directory+!System+...`).  
**Path:** `Get-Help Get-ChildItem -Parameter Force` -> `Get-Help Get-ChildItem -Parameter Attributes`

### Q4 — 20 newest events from the System log
**Answer:** `Get-WinEvent -LogName System -MaxEvents 20`  
**Path:** `Get-Help Get-WinEvent -Examples` -> `Get-Help Get-WinEvent -Parameter LogName, MaxEvents`

### Q5 — wildcards in Get-Process -Name
**Answer:** **Yes.** Quoted line from help: *"You can specify multiple process names separated by commas and use wildcard characters. Using the `-Name` parameter is optional."* (`globbing : true`).  
**Path:** `Get-Help Get-Process -Parameter Name`

### Q6 — gci and its aliases
**Answer:** `gci` is an alias for **`Get-ChildItem`**. The other aliases for `Get-ChildItem` on this machine are **`dir`** and **`ls`**.  
**Path:** `Get-Alias gci` -> `Get-Alias -Definition Get-ChildItem`

### Q7 — every cmdlet with noun Item
**Answer:** There are **9** cmdlets whose noun is `Item`: `Clear-Item`, `Copy-Item`, `Get-Item`, `Invoke-Item`, `Move-Item`, `New-Item`, `Remove-Item`, `Rename-Item`, `Set-Item`.  
**Path:** `Get-Command -Noun Item` -> `(Get-Command -Noun Item).Count`

### Q8 — Create vs New
**Answer:** Use **`New`** (`Group: Common`, alias prefix `n`). The command that shows the list of approved verbs is **`Get-Verb`**.  
**Path:** `Get-Verb Create, New` -> `Get-Command *Verb*`  
**Note:** `Get-Verb Create` returned nothing, confirming `Create` is not an approved verb.

### Q9 — process memory properties
**Answer:** Three (among others): **`WorkingSet64`** (alias `WS`), **`PagedMemorySize64`** (alias `PM`), **`NonpagedSystemMemorySize64`** (alias `NPM`), plus `PrivateMemorySize64` and `VirtualMemorySize64`.  
**Path:** `Get-Process | Get-Member -MemberType Properties *mem*, *ws*, *pm*, *working*`

### Q10 — full type name of Get-Service objects
**Answer:** **`System.Service.ServiceController`** (displayed as `System.Service.ServiceController#StartupType` in `Get-Member`).  
**Path:** `Get-Service | Get-Member | Select-Object -First 3`

### Q11 — comparison operators and case-sensitive equality
**Answer:** Topic: **`about_Comparison_Operators`**. The case-sensitive equality operator is **`-ceq`**.  
**Path:** `Get-Help about_*comparison*` -> `Get-Help about_Comparison_Operators`

### Q12 — check TCP port 443
**Answer:** `Test-NetConnection -ComputerName example.com -Port 443`  
**Path:** `Get-Command *Test*Net*` -> `Get-Help Test-NetConnection -Examples`

### Q13 — -WhatIf and its about_ topic
**Answer:** `-WhatIf` displays a message describing the effect of the command instead of executing it. It is explained in **`about_CommonParameters`** (under Risk management parameters).  
**Path:** `Get-Help about_*Common*` -> `Get-Help about_CommonParameters`

### Q14 — write objects to CSV without overwriting
**Answer:** **`Export-Csv`**, with the **`-NoClobber`** parameter to prevent overwriting an existing file.  
**Path:** `Get-Command *Csv*` -> `Get-Help Export-Csv -Parameter NoClobber`

### Q15 — execution policy
**Answer:** Current execution policy on this machine: **`RemoteSigned`**. The cmdlet to change it is **`Set-ExecutionPolicy`**, and the parameter value that changes it only for your user is **`-Scope CurrentUser`**.  
**Path:** `Get-ExecutionPolicy` -> `Get-Command *ExecutionPolicy*` -> `Get-Help Set-ExecutionPolicy -Parameter Scope`

---

## CMD Comparison (Q1, Q2, Q3)

Raw output is saved in [evidence/cmd-equivalents.txt](evidence/cmd-equivalents.txt).

- **Q1 (stop a service):** CMD uses `sc stop <service>` or `net stop <service>`. Help read: `sc /?`, `sc stop /?`, and `net help stop`. **What I could not find:** unlike PowerShell's `Stop-Service -Force`, `sc stop /?` has no single force switch to stop a service together with dependent services.
- **Q2 (list subfolders):** CMD uses `dir /s`. Help read: `dir /?`. This matches `Get-ChildItem -Recurse`.
- **Q3 (show hidden files):** CMD uses `dir /a:h` (or `/ah`). Help read: `dir /?`. This is similar to `Get-ChildItem -Attributes Hidden`, though CMD only returns plain text lines instead of file objects with properties.

---

## Which shell's help was harder to use, and why

CMD's help system was much harder to use than PowerShell's because it is inconsistent and requires guessing command names before you can read anything about them. In PowerShell, `Get-Command -Verb Stop` and `Get-Command *Csv*` let me discover commands I did not know yet, while in CMD `help` only lists built-in shell commands and leaves out tools like `sc` and `net` until you already know to type `sc /?` or `net help stop`. Even when I found the right tool, PowerShell gave me targeted parameter help like `Get-Help Get-Process -Parameter Name` (which directly stated `globbing : true`), and `Get-Member` showed exact object types like `System.Service.ServiceController` and memory properties like `WorkingSet64`. In CMD, commands only return flat text, so there is no built-in way to inspect what properties an output has. The one small advantage CMD had was that `dir /?` always worked offline with zero setup, whereas in PowerShell `Test-NetConnection` still showed only partial help and asked me to run `Update-Help` even after I had already updated help.
