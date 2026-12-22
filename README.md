# Portfolio Manager updates

This repository holds only the update files for the Portfolio Manager Mac app. Each release has the app's zip and
`appcast.xml`, the feed that the app's built-in updater ([Sparkle](https://sparkle-project.org)) reads. The app's code
isn't here.

Every update is signed with the app's own EdDSA key, and so is the feed: the app refuses anything that isn't. Releases
are published automatically by the app's release workflow; nothing here is edited by hand.
