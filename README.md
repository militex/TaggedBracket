# TaggedBracket
`[tb]` `[Tbracket]` `[tagB]`

A unified 3-line diagnostic and status output standard for CLI tools, parsers,
and internal utilities. It provides a consistent, language-agnostic way to
report execution status, errors, warnings, and hints across C, Python, and
other environments.

## I. Structure
**Every message consists of exactly three lines**:
```
<utility_name>
<tags>
<description/details>
```

- *Line 1* `<utility_name>` - name of the tool or module
- *Line 2* `<tags>` - Space-separated bracket tokens and tags
- *Line 3* `<details>` - human-readable summary of the event

**Example**:
```
Utility
[!] [L:15]
Expected a value after ':'
```
## II. Tokens
| Token | Code |
| :---: | :---: |
| `[+]` | Success |
| `[-]` | Failure |
| `[!]` | Error |
| `[?]` | Warning |
| `[#]` | Info |
| `[@]` | Target |
| `[~]` | Hint (tip/details) |

## III. Tags
- Line `[L:15]`
- Column `[C:12]`
- Data path `[.../...]`
- File `[file.py]`
- Operation `[save:file.py]`

## IV. Examples
```
Parser
[+] [parse:users.txt]
File parsed successfully


FileManager
[-] [save:backup.txt]
Failed to write file: permission denied

[~] [save:backup.txt]
Use '/' instead of '\'


Data
[!] [Peoples[0]["Email"]]
Key 'Email' not found in struct

[?] [Peoples[5]]
Array index out of bounds (length 3)


AutoUpdater
[#] [Lib]
New update for 'Lib'


NetClient
[@] [192.168.1.10:8080]
Connecting to target node
```

## V. Colors
- Line 1 < WHITE		`\e[0;37m`
- Line 2 < by first token
- Line 3 < GRAY			`\e[0;90m`
- RESET 				    `\e[0m`

---

| TOKEN | COLOR | ANSI |
| :--- | :---: | ---: |
| `[+]` | GREEN 	| `\e[0;32m` |
| `[-]` | RED 		| `\e[0;31m` |
| `[!]` | BOLD RED | `\e[1;31m` |
| `[?]` | YELLOW 	| `\e[0;33m` |
| `[#]` | CYAN 		| `\e[0;36m` |
| `[@]` | BLUE 		| `\e[0;34m` |
| `[~]` | PURPLE 	| `\e[0;35m` |


