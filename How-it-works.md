# How it works

## What is saved

Every **client** setting: the ones Foundry keeps in the browser instead of in the world. That covers every module's client settings, the core display options and your keybindings. Settings a module keeps outside Foundry's settings system (its own localStorage keys, IndexedDB) aren't included.

## Saved as you go

When you change a client setting, it is uploaded to your profile a second later. Only the settings you changed are sent, so two browsers open at the same time don't overwrite each other's other settings.

## Restored anywhere

When you log in, the module compares the copy on your profile with this browser:

- If the profile was saved by another browser after this one last synced, the saved settings are written into this browser and **the page reloads once**, so every module picks them up. A notification tells you how many settings were restored.
- Otherwise, if this browser has settings the profile doesn't have yet (or different ones), they are uploaded.
- If nothing differs, nothing happens.

The newest save wins. Change something on your laptop and the desktop picks it up the next time it loads. Two browsers open at once each upload their own changes; the other one picks them up on its next load.

## No GM needed

The copy is stored in Foundry's own per-user settings, so a player saves and restores their own settings even when the GM is offline.

## Works with other modules

It works with every module whose settings use Foundry's `client` scope, including modules that aren't active in the browser you restore into.
