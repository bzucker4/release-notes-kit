---
name: version-check
description: Recommend the next version number for a release from its changes, with the reason. Use when a developer asks whether something is a major, minor or patch release, what version comes next, or whether a change is breaking.
---

# Version check

Read `references/release-rules.md` in this plugin's folder first, then `release-style.md` in the working folder if it exists.

## Steps

1. **Find the current version and the scheme.** If the project uses dates or its own rules, follow those. Otherwise use the common three-part scheme: major, minor, patch.
2. **Ask what is public** if it is not clear: the parts that users rely on. A breaking change to something private does not count.
3. **Rate every change** and show the ones that matter in a small table: change, effect on users, level.
   - **Major:** at least one breaking change.
   - **Minor:** something new, nothing breaking. Marking something as going away later also belongs here.
   - **Patch:** only fixes that restore the intended behavior.
4. **Recommend one number** and name the single change that decided it.
5. **Mention the awkward cases when they apply:**
   - Below 1.0, the scheme allows breaking changes in any release. The usual habit is to raise the middle number for them. Say so, and suggest 1.0 if people already depend on the project.
   - A fix that people may have come to rely on can be breaking in practice. Explain both readings and let the user choose.
   - A raised minimum version of something the project depends on is a judgment call. Say what the project did before, if you can see it.
   - Never suggest a smaller number to make a release look calmer.

If one breaking change forces a major release on its own, say what it would take to ship it without breaking anyone, such as keeping the old way for one more version.
