# Session handover — 2026-12-18 08:20

**Branch:** main (level with origin) · **Working tree:** clean · **Focus:** tmux-save picking the right Claude conversation for reboot restore

The session ended cleanly. Two fixes to `bin/tmux-save` are committed and pushed. What's left is
checking that the second fix chooses correctly when Claude moves a long conversation into a new
file, and confirming that iTerm no longer blocks restarts.

## Start here
1. Check that the snapshot matches what each session is actually showing:
   `cat ~/.local/state/tmux-sessions/sessions.tsv`. On 18 Dec it gave W-PFG-PLATFORM →
   `180f808d-4f07-4717-a329-2b20a0fed4c3`, which replaced `7e4c9ae0-…` at about 08:15.
   `180f808d` begins with copies of `7e4c9ae0` messages from 16 Dec, so it looks like Claude
   carried the conversation on in a new file. Confirm with Guy that W-PFG-PLATFORM is on that
   conversation. If it isn't, `current_conversation()` needs a better tie-break (see Landmines).
2. Ask whether Guy unticked the iTerm settings (below) and whether the next Software Update
   restarted on its own.

## Objective
Every tm session, and the Claude conversation it's in, must come back after the Mac reboots. The
launchd agents `tm.save` (runs `tmux-save` every minute) and `tm.restore` (runs `tmux-restore` at
desktop login) do this. `tmux-restore` runs `claude --resume <id>` for each line of the snapshot.

## Where things stand
- **4903968 — "Save: find Claude when it is the pane's own process".** Sessions now start Claude as
  the pane's own process (since e93f794 and 0ea81d6). The save only searched the pane's children,
  so every saved conversation ID was empty. Fixed and checked.
- **cc38c2c — "Save: the conversation a session is on now, after /clear or /resume".** Claude's
  `~/.claude*/sessions/<pid>.json` keeps the sessionId it started with, even after `/clear` or
  `/resume`. On the 15 Dec reboot, W-PFG-PLATFORM came back in a conversation from 6 Dec
  (`6c87712f`) instead of `7e4c9ae0`, where all the work since 7 Dec was (Guy ran `/clear` there on
  7 Dec). Guy got it back with `/resume 7e4c9ae0-…`. New `current_conversation()`: look in the
  project folder that holds the recorded `<sessionId>.jsonl` and take the newest `*.jsonl` written
  since the process started (`startedAt`), skipping sessionIds that other live pids' records claim.
  If nothing qualifies, use the recorded ID.
- The same commit finds child processes with `ps -A -o pid= -o ppid=` instead of `pgrep -P`,
  because macOS `pgrep` leaves out its own ancestors. A save run by hand from inside a tm session
  therefore missed that session's own Claude.
- No code changes were lost in the PFG incident. Uncommitted work was still on disk in
  `~/Code/pfg-discovery-site` and `~/Code/pfg-ai-setup/pfg-platform` (branch `plan/ai-setup`).
  Those belong to the PFG sessions and are not tm's to commit.

## Decisions (settled — don't reopen)
- **Use transcript modification times, not the pid record's sessionId.** The record goes stale and
  Claude doesn't keep the transcript open (`lsof` showed nothing), so the files written most
  recently are the only reliable signal.
- **Send Guy to iTerm's Settings screen rather than using `defaults write`.** iTerm rewrites its
  preferences when it quits, which would undo a `defaults write`. The settings: Settings → General →
  Closing, untick "Confirm 'Quit iTerm2'" and "Confirm closing multiple sessions". The profile's
  "Prompt Before Closing" is already 0 (never). Closing iTerm is safe because the sessions are in
  tmux.

## Dead ends / landmines
- **The test of whether `/clear` updates the pid record was inconclusive.** I used `tmux send-keys
  "/clear" Enter`, but the command sat in the prompt and was never sent. The evidence that the record
  goes stale is the real PFG case: the transcript of `7e4c9ae0` starts with `/clear` on 7 Dec, yet
  the record still said `6c87712f`.
- **Two Claudes in the same project folder:** the newest transcript can belong to the other one if
  it ran `/clear`. The skip list only covers the IDs other processes started with. tm opens only one
  Claude per folder per account, so this is rare.
- **Under launchd, `tmux -t =NAME` worked in the save script, but in an interactive shell here
  `=P-RECIEPT-CAPTURE` gave "can't find pane".** `NAME:` worked. The script was left as it is.
- **The restore runs only at desktop login.** An SSH login after a reboot doesn't trigger it;
  running `tmux-restore` by hand does.

## Files changed
| File | Status | Purpose |
|---|---|---|
| `bin/tmux-save` | committed (4903968, cc38c2c) | finds the conversation each session is using now |
| `.claude/HANDOVER.md` | new | this note |

## Validation
- ✅ Snapshot after cc38c2c, run by hand from inside P-TM: all three sessions had the expected IDs
  (P-RECIEPT-CAPTURE `5d87f933…`, P-TM `e7dcd550…`, W-PFG-PLATFORM `7e4c9ae0…`).
- ✅ 15 Dec reboot with 4903968: `~/Library/Logs/tm-restore.log` shows all three restored with IDs,
  and each resumed (PFG in the wrong conversation, which cc38c2c fixes).
- ❓ No reboot since cc38c2c. Check at the next reboot: does each session come back in the
  conversation it was in?
- ❓ Whether `180f808d` is really what W-PFG-PLATFORM is showing (Start here, step 1).
- ❓ Linux: `stat -c %Y` and the `ps` child lookup weren't run on Linux; only checked by reading
  the code. Check on claude-box with `bin/tmux-save; cat ~/.local/state/tmux-sessions/sessions.tsv`.

## Outstanding / needs Guy
1. Untick the two iTerm settings in Settings → General → Closing, so a Software Update restart
   doesn't stall on "Quit iTerm2?".
2. Confirm that W-PFG-PLATFORM's conversation is `180f808d` (in that session, `/status` shows the
   session ID).

## Next actions
1. Start here, steps 1–2.
2. If the tie-break is wrong: prefer a transcript whose first lines show `/clear` or a compaction
   carry-on started by this process. Only make that change once a real failure shows it's needed.
3. On the next reboot, compare `tail ~/Library/Logs/tm-restore.log` with each session's screen.
4. Consider a README note under "Survives reboots" saying that `/clear` and `/resume` are followed.
