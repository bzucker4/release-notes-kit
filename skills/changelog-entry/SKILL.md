---
name: changelog-entry
description: Turn raw project changes into a clear changelog entry or release notes written for users. Use when a developer shares a list of changes, a comparison between versions or merged work and asks for a changelog, release notes or a summary of what changed.
---

# Changelog entry

Read `references/release-rules.md` in this plugin's folder first, then `release-style.md` in the working folder if it exists.

## Steps

1. **Settle the range.** Which version does this follow, and what is the new one? If the new number is not known, use "Unreleased" and offer the version-check skill.
2. **Collect the changes** from what the user gave you or files you can read. Say how many there are and whether you saw the changes themselves or only their titles.
3. **Sort each one:** Breaking, Security, Added, Changed, Fixed, Removed, or not for users. Several changes toward one result become one line. A change that was later undone is left out completely.
4. **Look at past notes** in the project and match their style and section names.
5. **Write the entry:** version and date, then one plain sentence on what this release is about, then the sections that have something in them, in the order above. Each breaking item says what to do, in one line, or points to the upgrade notes.
6. **Under the entry, tell the user:**
   - Left out: each item with a few words on why, grouped when there are many.
   - Needs confirming: every gap you marked.
   - Worth a second look: titles that did not match the change.

If there is nothing for users in the range, say so. A one-line entry is better than padding.

Add it to the project's changelog file only when asked, above the older entries and without touching them.
