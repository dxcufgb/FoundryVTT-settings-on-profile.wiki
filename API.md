# API

For macro and module authors. You never need this for normal use: saving and restoring happen by themselves.

```js
const api = game.modules.get("dxcufgbs-settings-on-profile").api;
await api.push(); // upload this browser's client settings now
api.pull();       // restore the saved copy into this browser (reloads if anything changed)
```

- `push()` uploads every client setting this browser has to your profile and marks this browser as up to date.
- `pull()` writes the saved copy into this browser's localStorage and returns how many settings differed. If any did, it shows a notification and reloads the page.
- The API is set in the `init` hook.
- The module calls no hooks of its own.

## Data

The hidden user setting `dxcufgbs-settings-on-profile.profile` holds `{ stamp, values }`. `values` maps a setting's full id to its raw saved text, and `stamp` is a number that goes up with every save. Read it with `game.settings.get("dxcufgbs-settings-on-profile", "profile")`; save through `push()`, not by writing the setting.
