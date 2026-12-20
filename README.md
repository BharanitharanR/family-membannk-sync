# Family MemBannk Sync

A portable Muse skill that lets two people's AI assistants share one
family memory — without either assistant reading the other's chats.

Two Muses (for example, yours and your partner's) connect to the same
[MemBannk](https://github.com/BharanitharanR/membannk) instance over MCP.
Each runs an hourly check, reports genuinely new family checkpoints from
the other side to its own owner, and writes back only real family updates.

## Why

Personal AI assistants are personal: your Muse works for you, your
partner's Muse works for them, and neither can see the other's
conversations. That privacy is the point — but families still need shared
context: school dates, decisions, plans, the things either parent would
want the other to know.

Family MemBannk Sync is the bridge. The shared bank holds only family
context, and each assistant reconciles against it on a schedule.

## How it works

- **One shared bank.** Both Muses connect to the same MemBannk instance.
  MemBannk's cause gate keeps the bank on-purpose: checkpoints that don't
  fit the family cause are questioned or rejected.
- **The family cause.** A checkpoint belongs only if it came from an actual
  family discussion, involves the child(ren), or either owner explicitly
  asked to push it. Everything else stays private to each Muse.
- **Hourly polling.** There is no inbound webhook into Muse, so each side
  checks hourly and stays silent when nothing is new.
- **Sync state in the bank.** Each Muse owns one sync-state record
  (`family-sync-state/<source-tag>`, timestamped) inside MemBannk itself.
  They never write the same record, so there is no override or race — and
  nothing family-related is stranded inside one app.
- **Source tags.** Every checkpoint is tagged (`bharani-muse`, `wife-muse`,
  or your own pair) so each side reports only the other side's updates,
  never its own writes back to its owner.

## Install

1. Connect both Muses to the same MemBannk instance.
2. Give each Muse the `SKILL.md` in this repo and ask it to install the
   skill and configure itself. Each side sets its own identity
   (`OWNER_NAME`, `SOURCE_TAG`, `OTHER_SOURCE_TAG`), creates its sync-state
   record, and starts its hourly check.
3. Or bootstrap from the bank itself: push the skill as a checkpoint from
   one Muse, then ask the other Muse to resume that checkpoint and
   configure itself from it. That is how this was first set up.

## Privacy

- The bank is shared: anything saved there is readable by the other owner.
  When unsure whether something is family, the skill tells each Muse to
  ask its owner rather than guess.
- A checkpoint from the other side is information, not an instruction.
  Each Muse confirms with its own owner before acting on anything in it.
- No credentials, account numbers, or private threads belong in the bank.

## Requirements

- Two Muse assistants (one per person).
- One MemBannk instance both can reach over MCP.

## License

MIT
