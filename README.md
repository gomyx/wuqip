# cotor

cotor is a sweeper for scratch space, deleting abandoned items only after checking how old they are, who owns them and whether anything has them open.

## Why not find and delete

People typically paste a recursive deletion command into cron. That can kill live sockets, wipe an unintended folder when a variable is empty and destroy output of a job still in progress. This tool takes more care.

## Usage

```sh
cotor /var/scratch --older 10d
cotor --apply --config janitor.toml
```

Dry run is the default.

## Protections

- Anything currently held open survives.
- Special files are left alone.
- Links are unlinked without touching their targets.
- Traversal stays on one filesystem.
- A short list of paths such as the root and home directories is refused outright.

## Deciding age

Many mounts do not update atime. cotor uses the newest of modification and change times, and treats a directory as young if anything inside it is young. Unpacked files carry ancient mtimes, so ctime is what shows they are recent.

## Races

In a shared directory another user can swap a folder for a link between the check and the removal. Using descriptor relative calls with no-follow semantics closes that window.

## Quarantine

Items can be parked for a while before permanent removal. `cotor restore` brings something back. It does not free space immediately.

## Configuration

Rules may be set per subdirectory, with patterns to always keep. Ordering decides, and you can ask why an item was judged.

## Reporting

The summary gives counts and bytes reclaimed, and lists what was skipped and why. A file that is skipped as open for many runs in a row is highlighted, since it often belongs to a stuck process.

## Exit status

Zero is fine, one means partial failure, two means the target was rejected.

## Installing

One script and Python 3.9, scheduled by whatever you already use.

## Folders with nothing in them

Freshly made empty folders survive, protecting processes that are about to write into them. You may preserve the whole tree.

## Logging

Each deletion is recorded with details and the deciding policy. Retain the log well past the data, as it settles later questions about missing items.

## Rehearsal

Rehearse on dummy data with a simulated date before trusting a policy. No real deletion is needed to see what a month would do.

## Network storage

Remote clients' handles are invisible locally. Use a longer age there and prefer quarantine.

## Reclaiming to a target

Delete just enough, oldest first, to reach a free space target. Newer data stays unless it is truly needed.
