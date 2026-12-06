# GitHub Tutorial

My notes while learning git and GitHub.

---

## Key ideas

- **git**: a program on my computer that tracks changes to files.
- **GitHub**: a website that stores copies of git repositories online.
- **Repository (repo)**: a project folder that git is tracking.
- **Commit**: a saved snapshot of my files, with a message describing what changed.
- **Remote**: a copy of the repo somewhere else (on GitHub). `origin` is its nickname.
- **Branch**: a line of commits. My main one is called `main`.

---

## Command cheat sheet

### One-time setup

| Command | What it does |
|---|---|
| `git --version` | Checks that git is installed. |
| `git config --global user.name "Your Name"` | Sets the name stamped on my commits. |
| `git config --global user.email "you@example.com"` | Sets the email stamped on my commits. |
| `git config --global --list` | Shows my git settings. |
| `gh auth login` | Logs in to GitHub from the terminal (GitHub CLI). |
| `gh auth status` | Checks that I'm logged in. |

### Getting a repo

| Command | What it does |
|---|---|
| `git clone <url>` | Downloads a repo from GitHub to my computer, with its full history. |
| `git remote -v` | Shows where the repo's remote (`origin`) points. |

### Everyday workflow

| Command | What it does |
|---|---|
| `git pull` | Downloads new commits from GitHub and adds them to my local branch. |
| `git status` | Shows which branch I'm on and what has changed. **Use it constantly.** |
| `git diff` | Shows the exact lines I've changed but **not yet staged**. |
| `git diff --staged` | Shows the exact lines I've **staged** (what will go into the next commit). |
| `git add <file>` | Stages a file: puts it "in the frame" for the next commit. |
| `git add .` | Stages every changed file in the current folder. |
| `git commit -m "message"` | Saves the staged changes as a commit, with a message. |
| `git log` | Shows the commit history (press `q` to exit). |
| `git log --oneline` | Shows the history, one short line per commit. |
| `git push` | Uploads my new commits to GitHub. |
| `git push -u origin main` | First push of a branch: uploads it and remembers `origin main`, so later plain `git push` works. |

### Branches

| Command | What it does |
|---|---|
| `git branch` | Lists local branches (`*` = the one I'm on). |
| `git switch -c <name>` | Creates a new branch and switches to it. |
| `git switch <name>` | Switches to an existing branch. |
| `git merge <name>` | Brings that branch's commits into the branch I'm on. |
| `git branch -d <name>` | Deletes a branch whose work has been merged (refuses if it isn't). |

### The daily loop

```
git pull                  # 1. get the latest from GitHub
# ...edit files...         # 2. do the work
git status                # 3. see what changed
git diff                  # 4. see exactly how it changed
git add <file>            # 5. stage it
git commit -m "message"   # 6. snapshot it
git push                  # 7. send it to GitHub
```

---

## The photo album analogy 📸

My repo is a **photo album** of my project. Each commit is a photo in the album.

| Step | Command | Analogy |
|---|---|---|
| **Pull** | `git pull` | **Collect the mail** before starting: get any new photos other people (or I, from another computer) added to the shared album, and put them in my home album so it's up to date. |
| **Edit files** | *(in the editor)* | **Arranging things on a table.** Nothing is recorded yet; it's just the current state. |
| **Check status** | `git status` | **Looking over the table** and comparing it to the last photo: what's new, what moved. |
| **See differences** | `git diff` | **Holding the last photo next to the table** and pointing at exactly what's different. |
| **Stage** | `git add` | **Choosing what goes in the frame** of the next photo. Some things can stay out of shot. |
| **Commit** | `git commit -m "..."` | **Taking the photo** and writing a caption on the back. It goes into my album for good. |
| **View history** | `git log` | **Flipping back through the album**: every photo, newest first, with captions. |
| **Branch** | `git switch -c` | **Making a side album**: copy the album as it is and add new photos to the copy without touching the main one. |
| **Merge** | `git merge` | **Gluing the side album's new photos into the main album.** |
| **Push** | `git push` | **Mailing copies of my new photos** to the shared album kept at GitHub's office. |
| **The remote** | `origin` | The **address on the envelope**: which shared album to send photos to (or collect them from). |
| **`-u`** | `git push -u origin main` | **Saving that address in my contacts**, so next time I just say "mail it". |

**Why stage and commit separately?** So I can take several focused photos ("Fix bug", "Tidy formatting") instead of one blurry photo of everything.

**Key point:** `commit` saves on **my computer**; `push` sends to **GitHub**; `pull` brings GitHub's changes **to my computer**.

## My progress

- [x] Lesson 1: Setup and clone
- [x] Lesson 2: First commit and push
- [x] Lesson 3: Pull, diff, commit, push
- [x] Lesson 4: Branches
