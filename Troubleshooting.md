# Troubleshooting

**My settings didn't follow me to another computer.** The module must be active in the world on both. Settings are uploaded a second after you change them, so give it a moment before switching. Then log in on the other computer: if it has no newer copy of its own, it restores yours and reloads once.

**The page reloaded by itself.** That is a restore: another browser saved newer settings, and the page reloads once so every module reads them. It only happens when something actually differs.

**A module's setting isn't restored.** Only Foundry's `client` scope settings are synced. Anything a module keeps in its own localStorage keys or IndexedDB isn't.

**Two browsers open at once.** Each uploads its own changes. The other one picks them up the next time it loads.

**Force a sync.** Run `await game.modules.get("dxcufgbs-settings-on-profile").api.push()` in the console (F12) to upload this browser's settings, or `game.modules.get("dxcufgbs-settings-on-profile").api.pull()` to restore the saved copy.

**Something else.** [Open an issue](https://github.com/dxcufgb/FoundryVTT-settings-on-profile/issues) with your Foundry version and what you did.
