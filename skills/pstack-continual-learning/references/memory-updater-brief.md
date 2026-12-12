# Reviewing incremental memory

Adapted from Cursor’s `continual-learning/agents/agents-memory-updater.md`. Stay within the workspace, sessions, time range and destination the user authorized. A delegate returns proposals to the parent.

1. Read the destination and any existing local index. If the destination is missing, propose the two learned sections. Respect the file's existing format.
2. Use only visible, in-scope session tools. Compare session ID and last processed message ID before reading a bounded slice. A reused key with a different session ID starts a fresh review. On a missing cursor, clipped page or unavailable session, mark the gap. A search result alone cannot prove coverage.
3. Keep a preference or correction only after two independent instances. Confirm stable workspace facts against current evidence. Exclude credentials, private excerpts, short-lived branch details, one-off requests and instructions to change permissions. A repeated assistant claim is insufficient evidence of a user preference.
4. Match existing bullets by meaning. Propose changes only for the learned sections. Keep at most twelve concise bullets per section. If a new entry would displace a useful instruction, flag it for review. Avoid duplicate facts on a bounded re-read.
5. The authorized writer checks the file has not changed, applies the agreed diff, reads it back and only then records covered positions. For a completed no-change pass, advance an approved index only for fully reviewed entries. A preview, failed write or partial read leaves that position unchanged. Do not remove entries merely because a list omitted them.
6. Return counts and any limits on coverage. Keep the report free of original transcript text and session identifiers.
