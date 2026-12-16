---
name: show-code
description: Use automatically for “show me the code locally” or “open in Cursor”, when jumping to a definition or call site is the clearest way to answer, or when adding or repairing code links to notes such as Obsidian. Use GitHub for PRs and missing local code. Never pull implicitly. Skip routine implementation and requests for inline examples alone.
---

# Show code

## Route automatically

Apply this routing in Codex and Claude Code without waiting for a skill name. Honor the user’s chosen destination first.

- For “show me where this happens” in a local project, open the most useful line in Cursor. Explain briefly what to look for. Respect an explicit request for another editor, a link only, or an inline answer.
- For a pull request, remote branch, or hosted revision, provide the verified GitHub PR, diff, or source link. Even if a similarly named local file exists, keep the remote link as the default. Open locally only on explicit request and only with a verified matching copy.
- For notes, insert a link without launching an editor. Use Cursor links for verified current files in personal local notes and GitHub permalinks for shared or cross-device notes. Keep local filesystem paths out of shared material. Edit notes only when authorized.

## Verify the target

Identify the project from the current task, checkout root, and remote identity. Locate the symbol and read the surrounding lines. Choose the definition, caller, or test that answers the question. If multiple projects or revisions still fit, ask which one.

For a specific revision, confirm the requested commit and path using the host or existing Git objects. For local opening, compare the checkout commit and the actual file against that revision, including staged and unstaged edits. If they differ, explain the mismatch and offer the verified remote link. For current work, use the working file and its current line numbers.

Never clone, fetch, pull, switch branches, reset files, or create a worktree implicitly. If the checkout, file, or revision is missing, give the verified GitHub link immediately. If local access is necessary, ask whether to download and open it in Cursor. Proceed only with explicit authorization for both. A request to see code locally alone does not authorize downloading it. For partial clones, disable lazy fetching during checks with `GIT_NO_LAZY_FETCH=1`. Use an isolated destination and preserve existing work. Resolve any consequential destination ambiguity before proceeding.

## Navigate or link

- For a verified local file on the user's machine, use the Cursor CLI when available, passing the absolute path and one-based line and column as a single argument, e.g. `cursor --goto "/workspace/demo/src/parser.ts:42:1"`. Avoid interpolating untrusted text into a shell. If launching is unavailable, provide a Cursor link and a readable location. Report only the outcome observed.
- For a local Markdown link, use the Cursor file URI with an absolute path. Encode reserved characters in each path segment, preserving separators and the position suffix. Example with a synthetic Unix path — `[parseInput](cursor://file/workspace/demo%20app/src/parser.ts:42:1)`. Include a symbol name so the reader can recover if lines shift. When repairing notes, retain the readable label and replace dead paths or unlinked code citations with working links. Preserve existing valid links and code blocks. Never leave a bare relative path as navigation. If neither destination can be verified, flag the unresolved reference.
- For GitHub, use the host's verified permalink to the exact commit and line range, or the PR's Files changed link for a comparison. Check the correct side of the diff for removed lines. Never invent a URL or imply an inaccessible target was checked.
