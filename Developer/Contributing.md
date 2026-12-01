# Contributing

## The shape of a change

- One logical change per commit, and one per pull request. A fix and a rename do not share one.
- Run the unit tests before you send it: `./gradlew testDebugUnitTest`. It runs every module's suite, and CI runs the same task.
- Match the code around you. Public declarations carry KDoc; a comment explains why, never what the next line already says.
- The design tests are contracts. Do not edit `LibraryDesignScreenshotTest` or the equalizer design to make a change pass; if a screen really did change on purpose, say so in the pull request.

## Commits

Conventional, lowercase, ASCII hyphen:

```
feat(updates): show the build as a table
fix(lyrics): keep the synced line after a seek
docs(wiki): add the developer pages
chore(release): 1.1.0
```

The subject says what changed for a listener or a developer. The body says why, and what the change costs. No amending a commit that has been pushed, no force-push.

## Documentation

Two rules keep the wiki and the code in step:

- A change in behaviour edits its user page in the same change.
- A change in the build, the toolchain or the release edits [Building](Developer/Building) or [Getting started](Developer/Getting-started).

Internals stay out of the wiki. Module contracts, protocols and the glass model belong in `docs/` next to the code, or in the KDoc of the declaration they describe, so they cannot drift away from the commit that changed them.

## Reporting a bug

Open an issue with what you did, what you expected and what happened. Attach the log from Settings, About, Export diagnostics; it holds the app's own log and no listening history or account data.

Do not report a signature refusal after installing a debug build over a release build. That is Android doing its job; see [Building](Developer/Building).
