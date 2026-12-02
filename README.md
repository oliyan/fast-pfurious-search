# Fast & PF-urious Search for IBM i

A lightning-fast VS Code extension that brings the power of PFGREP to your IBM i source code searches. Search millions of lines across hundreds of libraries in seconds.

**Stop doing this**: `STRPDM → Library 1 → Option 25 → Search → Close → Repeat for Library 2 → Repeat for Library 3...`

**Start doing this**: `Ctrl+Alt+F → Type pattern → Search all libraries at once → Click result → Jump to code`

> 🆕 **New in 1.2.0 — Search & Replace.** Find a term across libraries, review every match in a preview, untick what you want to keep, and write the rest back to your source members in one go. See [Search & Replace](#-search--replace) below.

---

## Installation

### Prerequisites
✅ **Code for IBM i Extension**: Must be installed and connected to your IBM i system
✅ **PFGREP Utility, version 0.5 or later**: Must be installed on your IBM i system. You need to install it once

##### Which PFGREP version?
This extension works with **PFGREP 0.5 or later**, including the current **0.6**. Version 0.5 added the `-A` (context lines) and `-m` (match limit) options the extension uses. 0.5.1 or later is recommended, because it fixed incorrect matches caused by wrong record counts. Older versions (0.4 and earlier) will not work.

##### How to Install PFGREP on IBM i?
You only need to do this **once per IBM i system**. Follow the installation steps on the PFGREP project page by Seiden Group:

👉 **[PFGREP installation instructions](https://github.com/SeidenGroup/pfgrep#installation)**. Download the latest `.rpm` from [PFGREP releases](https://github.com/SeidenGroup/pfgrep/releases) and install it with `yum`. Use `yum update` instead of `yum install` if you already have an older version.

The extension runs PFGREP from `/QOpenSys/pkgs/bin/pfgrep`, which is where the RPM installs it. To check your installation, run this in an IBM i terminal (SSH or QP2TERM):
```bash
which pfgrep
# Should return: /QOpenSys/pkgs/bin/pfgrep
pfgrep -V
# Prints the installed PFGREP version
```

### Install Extension
1. Install "Fast & PF-urious Search" from VS Code Marketplace
2. Ensure you have an active IBM i connection via Code-for-i
3. Press `Ctrl+Alt+F` (`Cmd+Alt+F` on Mac) to start searching!

---

## Quick Start

### Step 1: Open the Search Dialog

Press `Ctrl+Alt+F` (`Cmd+Alt+F` on Mac) anywhere in VS Code, or run **Fast & PF-urious Search** from the Command Palette.


![Search Dialog](screenshots/explanation.png)
*The search dialog showing pattern input, library selection, and options*

---

### Step 2: View Your Results

Results appear in the **File Explorer** (left sidebar) under a new section called "Fast &PF-URIOUS results":

![Results in Explorer](screenshots/searchresults.png)
*Results appear in the Explorer sidebar with library → file → member hierarchy*

**Click any line** → Opens that member with your cursor on that exact line! 🎯

---

## 📊 Understanding Your Results

### What You See

Each result shows:
- **Library name** (📚 icon) with total match count
- **Source file** (📄 icon) grouped under each library
- **Member name** with **line number** and code snippet
- **Context lines** (if enabled) appear dimmed below each match

### What You Can Do

| Action | How |
|--------|-----|
| **Jump to code** | Click any result line - opens member at that exact line |
| **Export results** | Click the **→** button at top of results section |
| **Clear results** | Click the **×** button to remove results |
| **Expand/collapse** | Click arrows next to library/file names to organize view |

![Export and Clear Buttons](screenshots/export.png)
*The export (→) and clear (×) buttons at the top of the results panel*
* When you click the export button (→), a new editor window is opened with the search results in it.
* You can save this file anywhere for documentation or sharing with your team.

---

## 🔍 How to Search

### Basic Searches

**Simple text search** (case-insensitive by default):

```
Pattern: CUSTNO
Libraries: PRODLIB,TESTLIB
Result: Finds "custno", "CUSTNO", "CustNo", etc.

```

**Exact phrase with spaces:**

```
Pattern: EXEC SQL
Libraries: PROD*
Result: Auto-wrapped as "EXEC SQL" - finds the exact phrase
```

**Case-sensitive search:**
```
Pattern: CustNo
☑ Case Sensitive
Result: Only finds "CustNo", not "CUSTNO" or "custno"
```

### Library Patterns

You can use wildcards and combine multiple patterns:

| Pattern | What It Searches |
|---------|------------------|
| `MYLIB` | Only MYLIB |
| `PROD*` | All libraries starting with PROD |
| `MYLIB,YOURLIB` | Two specific libraries (comma-separated) |
| `MYLIB/QRPGLESRC/*` | Only the QRPGLESRC source file from MYLIB |


### Context Lines

Show surrounding code for better understanding:

```
Context Lines: 2
```

**Result:**
```
CUSTPGM (Line 142) - DCL-S custNo ZONED(7:0);  ← Your actual match
  (Line 143) -   custName = '';                ← Context line (dimmed)
  (Line 144) -   custAddr = '';                ← Context line (dimmed)
```

Context lines appear **dimmed** so you can easily distinguish them from actual matches.

---

## 🔄 Search & Replace

Because sometimes finding the problem isn't enough, you also need to fix it. Across 47 members. Before the daily build runs.

### How to Enable Replace Mode

Press `Ctrl+Alt+F` (`Cmd+Alt+F` on Mac) to open the search dialog. On the **Basic Search** tab, click the **⇄** button at the right of the search field. A **Replace with…** field appears below the search term, and a **Search & Replace** button appears next to **Search**.

![Search & Replace Toggle](screenshots/replace-dialog.png)
*Click ⇄ in the search dialog to reveal the replace field*

Fill in:
- **Search Term** — what to find (same as a regular search)
- **Replace with** — what to replace it with
- **Location** — the libraries, source files or members to change (same patterns as a search)

Then click **Search & Replace** to preview all matches before anything is written to your system.

**Good to know:**
- Replace works on the **Basic Search** tab only. The search term is plain text, not a regular expression, and the replace text is written exactly as typed (a `$` stays a `$`).
- The **Case Sensitive** option applies to the replace too. Left off, `custno` also matches `CUSTNO` and `CustNo`.
- Replace changes **source physical file members**. Only the source text is updated; each line's source change date is left as it was.

> ⚠️ **Delete Mode:** Leave the replace field **empty** to **delete** every matched occurrence. You'll be asked to tick an acknowledgement checkbox before the preview runs because "I accidentally deleted it from 76 members" is not a fun support ticket to raise.

---

### The Preview Window

Before a single byte changes on your IBM i, a dedicated preview panel opens showing every match organised by **Library → Source File → Member → Line**.

![Replace Preview Window](screenshots/replace-preview.png)
*Review every occurrence before committing — deselect anything you're unsure about*

**What you can do here:**

| Control | What it does |
|---------|-------------|
| **Select All** checkbox | Check or uncheck every line in one click |
| **Member-level** checkbox | Select or deselect all lines within a member |
| **Line-level** checkbox | Include or exclude a single line. Every occurrence on a selected line is replaced |
| **⚠ icon** on a line | The line will be longer than 80 characters after the replace |
| **Confirm Replace** button | Writes the selected replacements to your IBM i — no further confirmation |

> ⚠️ **No undo.** IBM i source members have no native undo. Once you click Confirm Replace, changes are written directly to your source physical file members. Deselect anything you're not sure about before confirming.

---

### Truncation Risk

A standard IBM i source physical file (record length 92) holds **80 characters** of source per line in its SRCDTA field. When the replace text is longer than the search term, a line can grow past that.

Lines flagged with **⚠** will be longer than 80 characters after the replace. You can still select them, but in a standard source file such a line may fail (❌) or lose its end. Unless your source file has longer records, deselect those lines and edit them by hand. And if column position matters (fixed-format RPG, anyone?), check every changed line after replacing.

---

### Reading the Results

After clicking Confirm Replace, status icons stream in live as each member is processed:

| Icon | Meaning |
|------|---------|
| ✅ | Replaced successfully |
| ⚠✅ | Replaced, but result may exceed 80-char record length |
| 🔄 | Skipped — search term not found at this line (source may have changed since the search ran) |
| ❌ | Failed — authority error or unexpected error |

![Replace Results](screenshots/replace-results.png)
*Status icons update per member in real-time as replacements are written*

Members are processed five at a time, so results arrive in batches.

A summary bar shows the final tally on completion:

```
Replace complete — 42 replaced | 0 skipped | 0 failed
```

---

### Common Replace Use Cases

**1. Update a copyright notice across all source members**
```
Search:  Copyright 2023 Programmers.io
Replace: Copyright 2024 Programmers.io
Location: MYLIB
```

**2. Rename a field reference globally**
```
Search:  CUSTNO
Replace: CUSTOMER_ID
Location: MYLIB/QRPGLESRC/*
```

**3. Delete a deprecated comment marker**
```
Search:  // TODO: REMOVE BEFORE PROD
Replace: (leave empty)
Location: DEVLIB
```

**4. Swap a hardcoded library reference**
```
Search:  QTEMP/WORKTBL
Replace: PRODLIB/WORKTBL
Location: BATCHLIB,SVCLIB
```

---

## ⚙️ Search Options Explained

### Normal Search (Default)

- Searches for exact text (fastest and simplest)
- Multi-word phrases automatically wrapped in quotes

**Examples:**
```
SQL                  → Finds "SQL" anywhere in the code
EXEC SQL            → Auto-wrapped as "EXEC SQL" (exact phrase)
```

### Regex Search (Advanced)

- Full PCRE regex support for complex patterns
- More powerful but requires regex knowledge

**Examples:**
```
^DCL-               → Lines starting with DCL-
\bCUSTNO\b          → Whole word CUSTNO only (not CUSTNO1)
EXEC\s+SQL          → EXEC followed by SQL with any whitespace between EXEC and SQL
(SELECT|INSERT)     → Match either SELECT or INSERT
```

**💡 Pro tip:** Use Normal Search for most cases. It's faster and simpler. Switch to Regex only when you need advanced pattern matching.

### Other Options

- **Case Sensitive**: Match exact case only (default: OFF = case-insensitive)
- **Context Lines**: Show 0-50 lines after each match (default: 0)

---

## 🚀 Common Use Cases

### 1. Find Where a Field is Used
```
Pattern: CUSTNO
Libraries: PROD*
☐ Case Sensitive
☐ Smart-search (REGEX)

Result: All references to CUSTNO across all PROD libraries
```

### 2. Find SQL Statements
```
Pattern: EXEC SQL
Libraries: MYLIB,YOURLIB
☐ Case Sensitive
☐ Smart-search (REGEX)
Context Lines: 2

Result: All embedded SQL statements with 2 lines of context
```

### 3. Find Procedure Definitions (Regex)
```
Pattern: ^DCL-PROC
Libraries: *
☐ Case Sensitive
☑ Smart-search (REGEX)

Result: All lines starting with DCL-PROC (procedure definitions)
```

### 4. Compare Across Environments
```
Pattern: CUSTFILE
Libraries: PRODLIB,QALIB,DEVLIB
☐ Case Sensitive

Result: See where CUSTFILE is referenced in each environment
```

### 5. Find API Calls
```
Pattern: QCMDEXC
Libraries: MYLIB*
Context Lines: 3

Result: All QCMDEXC calls with surrounding code for context
```

---

## ❓ Troubleshooting

### "PFGREP is not installed" Error

**This is the #1 most common issue!** PFGREP 0.5 or later must be installed on your IBM i system.

**Solution:**
1. Install PFGREP by following the [PFGREP installation instructions](https://github.com/SeidenGroup/pfgrep#installation) (see [Prerequisites](#prerequisites))
2. Verify installation works, in an IBM i terminal (SSH or QP2TERM):
   ```bash
   which pfgrep
   # Should return: /QOpenSys/pkgs/bin/pfgrep
   pfgrep -V
   # Should show version 0.5 or later
   ```
3. Restart VS Code
4. Try your search again

### Search Fails or Context Lines Don't Work

If PFGREP is installed but searches fail with an option error, your PFGREP is probably older than 0.5. Check it with `pfgrep -V` and update it with `yum update` (see [Prerequisites](#prerequisites)).

### "Not connected to IBM i" Error

**You must be connected via the Code for IBM i extension first.**

**Solution:**
1. Look at the bottom status bar of VS Code
2. Click the IBM i connection icon
3. Select "Connect to IBM i system"
4. Enter your credentials
5. Wait for connection to complete
6. Try search again

### "Don't have authority to that library" Error

**You don't have read access to one or more libraries in your search pattern.**

**Solution:**
- Double-check library names for typos
- Verify you have `*USE` authority to those libraries on IBM i
- Try searching a library you definitely can access (like your personal library)
- Ask your system administrator to grant access if needed

### Results Not Appearing

**Checklist:**
1. ✅ Connected to IBM i? (Check status bar at bottom)
2. ✅ PFGREP installed? (Run `which pfgrep` on IBM i)
3. ✅ Library pattern correct? (No typos?)
4. ✅ You have authority to libraries?
5. ✅ Your pattern actually exists in those libraries?

**Quick test:**
```
Pattern: DCL-S
Libraries: [a library you know has RPG code]
```
If this works, your original pattern or library selection might be the issue.

### Search Takes Too Long

**If your search is running for a long time:**
- You might be searching too many libraries with `*`
- Try narrowing your library pattern (e.g., `PROD*` instead of `*`)
- Check if your pattern is too generic (e.g., searching for "A" will find almost everything)

---

## 📚 Reference

### Search Limits

- **Maximum matches per search:** 5,000 lines
- You'll receive a warning notification if this limit is reached
- If you hit the limit, consider:
  - Narrowing your library pattern
  - Making your search pattern more specific
  - Searching fewer libraries at once

### Comparison with Other Tools

| Feature | Fast & PF-urious | VS Code Built-in | IBM i RDi |
|---------|------------------|------------------|-----------|
| **Speed** | ⚡ Ultra-fast | 🐌 Slow over network | 🐌 Slow |
| **Multi-library** | ✅ One search | ❌ One at a time | ❌ Library-by-library |
| **Modern UI** | ✅ VS Code integration | ✅ VS Code | ❌ Eclipse-based |
| **Context lines** | ✅ Built-in | ❌ Not available | ❌ Not available |
| **Click to jump** | ✅ Direct to line | ✅ Yes | ✅ Yes |
| **Export results** | ✅ Text format | ❌ No | ❌ No |
| **Free** | ✅ Open source | ✅ Built-in | ❌ Licensed |
| **Regex support** | ✅ Full PCRE | ✅ Basic | ✅ Yes |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Alt+F` (`Cmd+Alt+F` on Mac) | Open search dialog (works anywhere in VS Code) |
| `Enter` | Execute search (when dialog is open) |
| `Escape` | Close dialog / Cancel search |

### Technology Stack

- **PFGREP**: Fast grep implementation optimized for IBM i physical files (by Seiden Group)
- **Code for IBM i**: Connection layer and file access to IBM i systems
- **VS Code API**: UI components, tree view, and editor integration

---

## 🤝 Contributing & Support

### Found a Bug or Have a Feature Idea?

- **File an issue**: [GitHub Issues](https://github.com/oliyan/fast-pfurious-search/issues) 
- **Contribute code**: Pull requests are welcome!
- **Share feedback**: Help make this extension better for the entire IBM i community

### Development Setup

Want to contribute? Here's how to get started:

1. Clone the repository
2. Run `npm install`
3. Open in VS Code
4. Press `F5` to launch Extension Development Host
5. Make your changes and test

### Special Thanks

🙏 **Programmers.io** - For constant inspiration and motivation  
🙏 **Seiden Group** - For porting GREP to IBM i (PFGREP utility)  
🙏 **Code-for-i Team** - For the communication layer that makes this possible  
🙏 **All Contributors** - For feedback and improvements that made this extension better

---

## 📝 License

This project is licensed under the GPL v3 License - see the [LICENSE](LICENSE) file for details.

---

## 🎯 Quick Reference Card

**Need help fast? Here are the essentials:**

| What | How |
|------|-----|
| **Open search** | `Ctrl+Alt+F` (`Cmd+Alt+F` on Mac) |
| **Search & Replace** | Open search → **⇄** → fill **Replace with…** → **Search & Replace** → review → **Confirm Replace** |
| **Results location** | File Explorer (left sidebar) → "FAST & PF-URIOUS Results" section |
| **Jump to code** | Click any result line |
| **Export results** | Click **→** button in results panel |
| **Clear results** | Click **×** button |
| **Most common error** | "PFGREP not installed" → Install PFGREP on IBM i (see Prerequisites) |

**Pattern Examples:**
- `CUSTNO` = Simple text search
- `PROD*` = All libraries starting with PROD
- `^DCL-PROC` = Regex for lines starting with DCL-PROC (enable Smart-search checkbox)

**Still confused?** Re-read the **"Quick Start"** and **"Understanding Your Results"** sections above.

---


**Made with ❤️ for the IBM i developer community**