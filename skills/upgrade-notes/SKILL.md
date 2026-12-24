---
name: upgrade-notes
description: Write clear upgrade notes for a release with breaking changes, covering who is affected, what to change and how to check it worked. Use when a developer asks for a migration guide, upgrade guide or help explaining a breaking change.
---

# Upgrade notes

Read `references/release-rules.md` in this plugin's folder first, then `release-style.md` in the working folder if it exists.

## Steps

1. **List the breaking changes.** If the user names one, check the rest of the range for others and say what you found.
2. **For each one, write:**
   - **What changed,** in one sentence.
   - **Who is affected,** specific enough that most readers can rule themselves out.
   - **What to do:** a before and after example using the project's real names. Take both from the project or the user. If you do not have the new form, mark the gap and do not make up an example.
   - **How to tell it worked,** or what goes wrong if they skip it.
   - **Why,** in one sentence, only if you know.
3. **Order them** by how many people are likely affected, or by the order they must be done if that matters.
4. **Open with a summary:** how many breaking changes, a rough sense of the effort, and "If you do not use X, Y or Z, there is nothing to do".
5. **Say how to go back,** and whether that is safe. If saved data is converted, warn before the first step that a backup is needed, and say plainly if there is no way back.

End by telling the user which examples you took from the project, which came from them and which nobody has tried. Never describe an example as tested unless someone tested it.
