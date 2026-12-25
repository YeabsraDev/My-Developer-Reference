# 🧑‍💻 Git & GitHub — Commands Reference

![Git](https://img.shields.io/badge/Git-Reference-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Workflow-181717?logo=github&logoColor=white)
![Beginner Friendly](https://img.shields.io/badge/Level-Beginner-22c55e)
![Offline Ready](https://img.shields.io/badge/Offline-Ready-0ea5e9)

> **A complete, beginner-friendly, offline reference for Git & GitHub commands.**
> Every command includes: **what it does**, **when to use it**, **syntax**, **real examples**, and **common mistakes**.

---

## 🧭 Quick Index

| # | Command | Purpose |
|---|---|---|
| 1.1 | `git init` | Start tracking a folder |
| 1.2 | `git status` | See what changed |
| 1.3 | `git add` | Stage changes for commit |
| 1.4 | `git commit` | Save a snapshot |
| 1.5 | `git log` | View commit history |
| 1.6 | `git diff` | See unstaged changes |
| 1.7 | `git branch` | Manage branches |
| 1.8 | `git checkout` | Switch branches |
| 1.9 | `git merge` | Combine branches |
| 1.10 | Merge conflict | Fix conflicts step-by-step |
| 2.1 | `git remote add` | Link local repo to GitHub |
| 2.2 | `git push` | Upload commits to GitHub |
| 2.3 | `git pull` | Download changes from GitHub |
| 2.4 | `git clone` | Copy a remote repo to your PC |
| 2.5 | `git fetch` | See changes without merging |

---

## 🛠️ Part 1 — Local Commands

<details>
<summary><b>1.1 <code>git init</code> — Start tracking a folder</b></summary>

| Field | Description |
|---|---|
| **What it does** | Creates a hidden `.git` folder inside your project. That folder contains all version history. After this, Git starts tracking changes. |
| **When to use** | Once, at the very beginning of a new project. |

**Syntax:**
```bash
git init
```

**Example:**
```bash
mkdir my-website
cd my-website
git init
# Output: Initialized empty Git repository in /home/yourname/my-website/.git/
```

> [!WARNING]
> **Common mistakes:**
> - Forgetting to `cd` into the folder first. Make sure you are inside the right folder.
> - Running `git init` twice. It's safe (does nothing harmful), but unnecessary.

> [!TIP]
> **Check if initialized:** Look for a `.git` folder. Run `ls -la` — if you see `.git`, it's tracked.

</details>

---

<details>
<summary><b>1.2 <code>git status</code> — See what's changed</b></summary>

| Field | Description |
|---|---|
| **What it does** | Shows which files are: **Untracked** (new, never committed), **Modified** (changed but not staged), **Staged** (ready to commit), **Clean** (nothing to commit). |
| **When to use** | Before `git add` (to see what you changed) and before `git commit` (to see what's staged). |

**Syntax:**
```bash
git status
```

**Example output:**
```text
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html
        style.css
nothing added to commit but untracked files present
```

**Meaning:** Two new files exist but have never been committed yet.

**After adding:**
```bash
git add index.html
git status
# Output: Changes to be committed: new file: index.html
```

**After committing:**
```bash
git commit -m "add homepage"
git status
# Output: nothing to commit, working tree clean
```

> [!WARNING]
> **Common mistakes:** Ignoring `git status`. Always run it before any commit or push. It prevents surprises.

</details>

---

<details>
<summary><b>1.3 <code>git add</code> — Stage changes for commit</b></summary>

| Field | Description |
|---|---|
| **What it does** | Moves changes from working directory to staging area. You can add a single file, multiple files, or all files. |
| **When to use** | When you have made changes you want to include in the next snapshot. |

**Syntax variants:**

| Command | What it stages |
|---|---|
| `git add filename` | Stage one file |
| `git add file1 file2` | Stage multiple files |
| `git add .` | Stage all changes in current folder (and subfolders) |
| `git add --all` or `git add -A` | Stage all changes across entire repository |

**Examples:**
```bash
# Stage a single file
git add index.html

# Stage two files
git add index.html style.css

# Stage all changes (new, modified, deleted)
git add .
```

**What happens after `git add .`:**
- New files become **"staged"**
- Modified files become **"staged"**
- Deleted files become **"staged for removal"**

**Undo a `git add` (if you staged by mistake):**
```bash
git restore --staged filename   # modern way
# or
git reset HEAD filename         # older but works
```

**Example workflow:**
```bash
echo "<h1>Hello</h1>" > index.html
git status          # shows untracked index.html
git add index.html
git status          # shows staged index.html
```

</details>

---

<details>
<summary><b>1.4 <code>git commit</code> — Save a snapshot</b></summary>

| Field | Description |
|---|---|
| **What it does** | Takes everything currently in staging area and saves it as a permanent snapshot (commit). Each commit has a unique ID (hash) and a message. |
| **When to use** | When you have a logical set of changes ready to be saved. Commit often (every 15–30 minutes of work). |

**Syntax:**
```bash
git commit -m "Your message here"
```

**The message rules:**
- Imperative tense: `"add"`, `"fix"`, `"update"` — not `"added"` or `"updates"`
- Short (50 characters or less) summary
- Describe **what changed**, not why (why goes in longer description if needed)

**Example:**
```bash
git commit -m "add navigation bar to homepage"
# Output: [main abc1234] add navigation bar to homepage
# 1 file changed, 15 insertions(+)
```

> [!NOTE]
> **What if you forget `-m`?** Git will open a text editor (nano or vim) asking for a message. To exit vim: press `Esc`, type `:wq`, press `Enter`. To avoid this, always use `-m`.

**Commit without staging (skip `git add`):**
```bash
git commit -a -m "commit all modified files"
```
This automatically stages all **tracked** files that have been modified or deleted, but **not new files**. Useful for quick commits of existing files.

> [!WARNING]
> **Common mistakes:**
> - Committing without adding files first → you commit nothing (no changes).
> - Using a vague message like `"fixed stuff"` — be specific.

</details>

---

<details>
<summary><b>1.5 <code>git log</code> — View commit history</b></summary>

| Field | Description |
|---|---|
| **What it does** | Shows all commits in reverse chronological order (most recent first). |
| **When to use** | To see what changed, find a specific commit ID, or review progress. |

**Syntax variants:**

| Command | What it shows |
|---|---|
| `git log` | Full details (author, date, full hash, message) |
| `git log --oneline` | Compact view (abbreviated hash + message) |
| `git log --oneline --graph` | Shows branches as ASCII graph |
| `git log --oneline --graph --all` | Shows all branches |

**Example output of `git log --oneline`:**
```text
abc1234 add navigation bar
def5678 initial commit with homepage
```

> [!TIP]
> **Useful shortcut:** `git log --oneline -5` shows last 5 commits.

> [!NOTE]
> **How to exit long log:** Press `q` (quit). The log uses a pager (`less`). If stuck, press `q`.

</details>

---

<details>
<summary><b>1.6 <code>git diff</code> — See unstaged changes</b></summary>

| Field | Description |
|---|---|
| **What it does** | Shows differences between your working directory and last commit (staging area). Useful to review what you changed before adding. |
| **When to use** | Before `git add`, to double-check your edits. |

**Syntax:**
```bash
git diff                # show unstaged changes
git diff --staged       # show changes that are staged but not yet committed
```

**Example:**
```bash
echo "hello" > file.txt
git add file.txt
echo "hello world" >> file.txt
git diff
# Output shows a + line (added "world")
```

**Reading diff output:** Lines starting with `-` are removed, `+` are added.

</details>

---

<details>
<summary><b>1.7 <code>git branch</code> — Manage branches</b></summary>

| Field | Description |
|---|---|
| **What it does** | A branch is an independent line of development. `git branch` lists branches, creates new ones, or deletes them. |
| **When to use** | When you want to work on a new feature without disturbing main code. |

**Syntax:**

| Command | What it does |
|---|---|
| `git branch` | List branches (current branch has `*`) |
| `git branch <name>` | Create a new branch (stays on current branch) |
| `git branch -d <name>` | Delete a branch (safe) |
| `git branch -D <name>` | Force delete (even if unmerged) |

**Example:**
```bash
git branch              # see current branch (e.g., main)
git branch new-feature  # creates branch called new-feature
git branch              # now shows main and new-feature
```

> [!TIP]
> **Branch naming:** use lowercase, hyphens for spaces — e.g. `fix-login-bug`.

</details>

---

<details>
<summary><b>1.8 <code>git checkout</code> — Switch branches</b></summary>

| Field | Description |
|---|---|
| **What it does** | Changes your working directory to reflect another branch. Also used to restore files. |
| **When to use** | After creating a branch, switch to it to start working. |

**Syntax:**
```bash
git checkout <branch-name>
```

**Example:**
```bash
git checkout new-feature   # switch to that branch
# Now any commits you make will be on new-feature, not main
```

**Create and switch in one command:**
```bash
git checkout -b <new-branch-name>
```

**Switch back to main:**
```bash
git checkout main
```

> [!IMPORTANT]
> Before switching, commit or stash your changes. Otherwise Git may prevent switching to avoid losing changes.

</details>

---

<details>
<summary><b>1.9 <code>git merge</code> — Combine branches</b></summary>

| Field | Description |
|---|---|
| **What it does** | Takes commits from another branch and integrates them into your current branch. |
| **When to use** | When you have finished work on a feature branch and want to bring it into main. |

**Syntax:**
```bash
git merge <branch-name>
```

**Example** (assuming you are on `main`):
```bash
git checkout main
git merge new-feature
```

**What happens:**
- If `main` has not diverged, Git performs a **"fast-forward"** (just moves pointer).
- If both branches have new commits, Git creates a **"merge commit"** combining them.

> [!WARNING]
> **If merge conflict happens:** Git will pause and mark conflicted files. You must resolve manually — see section **1.10**.

</details>

---

<details>
<summary><b>1.10 Fixing a merge conflict — step-by-step</b></summary>

**What causes it:** Both branches changed the same line(s) in the same file. Git does not know which version to keep.

**How to resolve:**

1. Run `git status` to see which files are conflicted.
2. Open the conflicted file. You will see markers:

```text
<<<<<<< HEAD
   your version
   =======
   their version
   >>>>>>> branch-name
```

3. Decide which version to keep (or combine both). Remove `<<<<<<<`, `=======`, and `>>>>>>>` lines.
4. Save the file.
5. Stage resolved file: `git add <filename>`
6. Commit merge: `git commit` (Git will auto-fill commit message).

**Example conflict resolution:**

Original conflict:
```text
<<<<<<< HEAD
color: blue;
=======
color: red;
>>>>>>> new-feature
```

You want red. So edit the file to just:
```text
color: red;
```
Then remove the markers. Then:
```bash
git add <filename>
git commit
```

> [!TIP]
> **Practice:** Create test branches on purpose to practice conflicts.

</details>

---

## 🌐 Part 2 — Remote GitHub Commands (Online)

<details>
<summary><b>2.1 <code>git remote add</code> — Link local repo to GitHub</b></summary>

| Field | Description |
|---|---|
| **What it does** | Tells your local Git where the remote repository (GitHub) is located. |
| **When to use** | Once per repository, after creating an empty repo on GitHub. |

**Syntax:**
```bash
git remote add origin <repository-URL>
```

**Origin:** Standard name for the main remote. You can use other names, but `origin` is convention.

**Repository URL:**
- **HTTPS:** `https://github.com/username/repo-name.git`
- **SSH:** `git@github.com:username/repo-name.git` (more secure but requires key setup)

**Example (HTTPS):**
```bash
git remote add origin https://github.com/john-doe/my-website.git
```

**Check remotes:**
```bash
git remote -v
# Output:
# origin  https://github.com/john-doe/my-website.git (fetch)
# origin  https://github.com/john-doe/my-website.git (push)
```

> [!WARNING]
> **Common mistake:** Adding the wrong URL. Delete it and re-add:
> ```bash
> git remote remove origin
> git remote add origin <correct-url>
> ```

</details>

---

<details>
<summary><b>2.2 <code>git push</code> — Upload commits to GitHub</b></summary>

| Field | Description |
|---|---|
| **What it does** | Sends your local commits to the remote repository. |
| **When to use** | After you have committed locally and want to back up or share your work. |

**Syntax:**
```bash
git push <remote-name> <branch-name>
git push -u origin main   # first time: sets upstream
git push                  # after upstream is set, just use this
```

**First push (sets tracking):**
```bash
git push -u origin main
```
The `-u` flag links your local `main` branch to remote `main`. After that, you can just type `git push`.

If you have a different default branch name (e.g., `master`):
```bash
git push -u origin master
```

> [!IMPORTANT]
> **Will it ask for a password?** Yes, for HTTPS. You will be prompted for your GitHub username and password. However, from 2021, GitHub requires a **personal access token** instead of a password.

**To create a token (requires internet):**
1. Go to GitHub **Settings → Developer settings → Personal access tokens → Tokens (classic)**.
2. Generate new token, select **repo** scope. Copy token.
3. When prompted for password, paste token.

**Alternative:** SSH key (no password each time, but setup more complex). For now, use token.

> [!WARNING]
> **Common push errors:**
> - **rejected because remote has newer commits** → run `git pull` first, resolve conflicts, then push again.
> - **failed to push because no remote set** → run `git remote add origin <url>`.

</details>

---

<details>
<summary><b>2.3 <code>git pull</code> — Download changes from GitHub</b></summary>

| Field | Description |
|---|---|
| **What it does** | Fetches remote commits and merges them into your current branch. |
| **When to use** | Before you start working (to get latest changes) and when your push is rejected because remote is ahead. |

**Syntax:**
```bash
git pull origin <branch-name>
git pull               # if upstream is set
```

**What it actually does:** `git pull` = `git fetch` + `git merge`

**Example:**
```bash
git checkout main
git pull origin main
```

If you have local commits not yet pushed, `git pull` will try to merge remote changes. If conflicts arise, resolve them as in section **1.10**, then commit and push.

> [!TIP]
> **Best practice:** Always `git pull` before starting work and before pushing.

</details>

---

<details>
<summary><b>2.4 <code>git clone</code> — Copy a remote repository to your PC</b></summary>

| Field | Description |
|---|---|
| **What it does** | Downloads an entire repository from GitHub to your local machine, including all commits and branches. |
| **When to use** | When you want to work on an existing project that is already on GitHub. |

**Syntax:**
```bash
git clone <repository-url>
```

**Example:**
```bash
git clone https://github.com/john-doe/awesome-project.git
```
This creates a folder called `awesome-project` with `.git` repository inside.

**Clone into a specific folder:**
```bash
git clone https://github.com/john-doe/awesome-project.git my-folder
```

> [!NOTE]
> After cloning, you are already on the default branch (usually `main`). No need to `git init` or `git remote add`; those are set automatically.

</details>

---

<details>
<summary><b>2.5 <code>git fetch</code> — See what changed without merging</b></summary>

| Field | Description |
|---|---|
| **What it does** | Downloads remote commits but does not integrate them into your work. Useful to inspect before merging. |
| **When to use** | When you want to see what others have pushed without affecting your working directory. |

**Syntax:**
```bash
git fetch origin
```

**Compare local and remote:**
```bash
git log origin/main..main   # commits in local main not in remote
git diff origin/main main    # difference between remote and local
```

After `git fetch`, you still need `git merge` to integrate:
```bash
git merge origin/main
```

> [!TIP]
> **Practical difference from `git pull`:** `git fetch` is safe to run anytime; `git pull` changes your files.

</details>

---

## ✅ Final Note

Everything in this reference is designed for **absolute beginners**. Practice each command in a small test repo, and these commands will become muscle memory.

> 💀 **Now go practice.**