# ARClean

Enigma2 plugin: RAM and flash cleaner. Shows RAM and flash usage as two ring gauges, a cleaner engine band with a progress ring, the clean targets, and four action buttons (Exit, Full Clean, RAM Boost Only, Auto-Clean Timer). Developer: ahmed riad.

Current version: 2.2 (ipk: `enigma2-plugin-extensions-arclean_2.2_all.ipk`)

New in 2.2:
- New look: black glass panel, square corners, one grid, ring gauges for RAM and flash, a progress ring for the cleaner engine, developer name in the header.
- Crash logs (`enigma2_crash*.log`) are now deleted. Before, a protection rule skipped them, so the junk counter never dropped. Softcam, pid, socket and network files are still protected.
- RAM numbers are honest: cache is Cached minus Shmem plus Buffers, and after a clean the screen shows the cache and the available RAM before and after. Linux refills the cache by itself, so the gain in RAM is small and temporary.
- The progress bar follows the real cleaning steps instead of a timer.
- The auto-clean timer and the clean targets are written to flash (`configfile.save()`).
- Fixed a wrong number of return values in the flash reading when it fails.
- Update check: when the plugin opens it reads `version` from this repo in the background; if it is newer, a Yes/No message lists what is new and Yes installs it.

Install (telnet):

    wget -qO- https://raw.githubusercontent.com/ahmedriad90/ARClean/main/install.sh | sh

The `version` file: line 1 is the version, line 2 is `md5=` of the ipk, and the lines that start with `- ` are shown as "What's new".
