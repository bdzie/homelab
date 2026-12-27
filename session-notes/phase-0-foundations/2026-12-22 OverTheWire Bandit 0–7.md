**Phase:** 0 – Foundations
**Time spent:** ~2 hrs
**Status:** In progress (reached level 7)

## Goal
Start OverTheWire Bandit to practise the Linux command line.

## What I did
1. Connected to Bandit over SSH on port 2220
2. Completed levels 0–6
3. Created a private `personal` vault (E:\personal) for passwords

## Commands
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220   # -p = port
ls                       # list files
ls -a                    # list ALL files, including hidden ones
cat ./-                  # read a file literally named "-"
cat "file with spaces"   # quotes keep a name with spaces together
find . -size 1033c       # search here for files of 1033 bytes (c = bytes)
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
                         # search whole server, several rules, hide errors
man find                 # read the manual (/word to search, n = next, q = quit)
```

## Problems & fixes
- **Problem:** `cat -` just sat on a blank line
- **Cause:** a lone `-` means "read from the keyboard"
- **Fix:** Ctrl+C to escape, then `cat ./-`

- **Problem:** A flood of "Permission denied" messages from `find /`
- **Fix:** Add `2>/dev/null` to send errors (channel 2) to the bin

- **Problem:** `cat ./var/lib/...` said the file didn't exist
- **Cause:** `./` starts from the current folder, `/` starts from the top
- **Fix:** Copy the path exactly as `find` printed it

## New terms (in my own words)
- **Port:** A numbered "door" on a server. Each service listens on its own door. SSH normally uses 22 and bandit uses 2220. You pick the door using `-p`
- **Hidden file (dotfile):** Any file whose name starts with a . is hidden from using plain `ls`, using `ls -a` shows it. Its often used for settings files and sometimes by attackers to hide things.
- **Absolute vs relative path:** An absolute path starts with `/` and gives the full address from the top of the system, so it works from anywhere. A relative path starts from the folder youre currently in, for example `./file`
- **Standard output vs standard error (channel 1 vs 2):** Every command has two output channels. Channel 1 carries normal results, channel 2 carries error messages. Both show on screen unless you redirect one,
- **/dev/null:** A special "bin" file on Linux. Anything sent there disappears. `2>/dev/null` sends errors there
- **man page:** the build-in manual for a command (`man find`). Search inside it with `/word`, press `n` for the next match, and `q` to quit 

## Questions for later
- What do file permissions (owner/group) actually control?

## Next time
- Bandit level 7 (overthewire.org/wargames/bandit/bandit8.html)