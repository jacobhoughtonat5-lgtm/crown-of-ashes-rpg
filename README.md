# Crown of Ashes — The Broken Kingdom

Persistent **ChatGPT game-master RPG**, not a standalone executable. Day 1, 847 CC, turn 0. The game master simulates the world as actions are resolved in chat; no real-time background simulation.

## Repository setup
This repository stores the campaign on its default branch, main. Use the connected GitHub integration for verified checkpoint commits. Do not overwrite any existing campaign or reset progress without explicit authorization. The repository is public, so NPC secrets and future records can be visible to anyone; change visibility in GitHub settings if privacy is desired.

## Continue in ChatGPT
Read `save_state.json` and referenced records before resuming. Use `campaign_specification.md` and `game_rules.json` as permanent rules. Open the latest unresolved scene; await free-form action. The initial checkpoint is turn 0; first completed player action is turn 1. Reports and save commands do not count as in-world actions.

## Save protocol
At every eight completed turns (8, 16, 24, ...), or on manual “save” / “sync missing turns”:
1. Retrieve the actual remote default branch and save state. Verify its turn number against the current session; stop on conflicts rather than overwriting.
2. Write new immutable turn logs and update affected profile, systems, chronology and event files. Keep private memories distinct. Never erase old records or renumber turns.
3. Update checkpoint manifest and save_state.json with the latest turn, clock and pending action status. Use an atomic commit with an expected branch head if possible; if only per-file writes are possible, stage changes first and commit the checkpoint pointer last.
4. Read back the new head, checkpoint, and changed files. Only claim GitHub save success when verified; otherwise preserve changes locally and report last verified save.
5. If remote save fails, maintain local state and export an updated checkpoint for later reconciliation.

Unspecified names, geography, calendar conventions and initial administrative details are new GM-created canon. Unknown valuations, exact dates of birth and detailed census/ledger data remain unknown until established.

## Permanent world lore
- [Demon Race and Civilisation](lore/demon_race_and_civilisation.md) — nine principal demonic races and independent civilisations; see `races/demon.json` and linked records. GM-only until legitimately discovered. This lore registration is not a gameplay turn and does not advance or reset the campaign.
- [The Sovereign Isles of Tsukihara (月原)](lore/sovereign_isles_of_tsukihara.md) — ancient independent island civilisation, eight major provinces, races, culture, institutions, magic and resources. Load the linked structured records from `world.json` on restoration as GM-only canon; do not advance time, force discovery, or expose knowledge to Azra solely because the lore was registered.
