
**Phase:** 0 - Foundations
**Time spent:** ~1hr
**Status:** In progress
## Goal
Install Git on my server and push my first notes to GitHub.
## What I did
1. Checked Git was installed on server (v2.53.0)
2. Set my Git name and GitHub noreply email (keeps my real email private)
3. Made an SSH key on the server and added it to GitHub
4. Verified GItHub's host key fingerprint before trusting it
5. Created public 'homelab' repo on GitHub
6. Made a README on the server, commited it and pushed it
7. Installed Git on Windows, made a seperate SSH key for Windows
8. Connected my Obsidian vault (E:/homelab) to the GitHub repo
9. Added a .gitignore to keep  Obsidian's settings folder out
10. Checked my notes for anything private, then pushed them
11. Removed the practice repo copy from the server

## How my setup fits together
- **Server (VM):** My lab, where I practice via SSH 
- **Windows + Obsidian:** Where I write notes and push to Github
- **GitHub:** public

## Commands
```bash
# One-time setup (per machine)

git config --global user.name "username"

git config --global user.email "noreply-email"

ssh-keygen -t ed25519 -C "device-name"

ssh -T git@github.com # test GitHub login

# One-time setup (per repo)

git init -b main

git remote add origin git@github.com:bdzie/homelab.git

git push -u origin main

# Every session (from E:\homelab)

git status # see what changed

git add .

git commit -m "message"

git push
```
## New terms
- **Git:** A tool that keeps history of every change to your files, so you can see what changed and undo mistakes
- **Commit:** One saved snapshot of your files, with a message saying what changed
- **Repo:** A folder that Git is tracking, The local repo is the copy on your PC,. The remote repo is the copy on GitHub.
- **origin:** The nickname given to the GitHub address so it doesn't need to be typed out again
- **git push/pull:** push uploads your commits to GitHub. Pull downloads changes from GitHub
- **Staging area (git add):** a "ready to save" pile. You can chose what changes go into the next commit
- **SSH key pair:** Two matching keys. The private key stays secret on your device. The public key goes to GitHub. GitHub knows its you because only your private key matches.
- **Hash:** A fixed-length "fingerprint" made from data. Change the data even slightly the fingerprint completely changes. Git uses hashes as commit IDs, and SSH uses them for key fingerprints
## Questions for later
- What are branches, and when would I use them?
- How can I edit files on the server from Windows (VS Code Remote-SSH)
## Next time
- OverTheWire Bandit
- Grow / with LVM
