The `!pingif` command makes the bot ping you when a certain number of players is reached.

It will not ping you if you are `/away`. However, it will still ping you if you are `!away`, since most people want to be **only** pinged when their preferred number of players is reached, not whenever someone does `!ping`.

Setting a ping preference will not set you `!away`; you still have to do that manually.

In order to avoid flooding the channel, the bot will wait 10 seconds after the last join before triggering pingif. Also, the ping will not be repeated if players quit then rejoin and the threshold is reached again.

# Usage

```
!pingif [number of players] [mode]
```

## Examples

```
!pingif 7 once
```

Pings you when there are at least 7 players joined.

---

```
!pingif 7 ping
```

**This option is deprecated, as `!ping` is going to be removed in the near future. Please see [this issue][1] for details.**

Adds you to the `!ping` list when there are at least 7 players joined. This is only useful if you set `!away`, as otherwise you would be on the list anyway.

---

```
!pingif 7 always
```

**This option is deprecated, as `!ping` is going to be removed in the near future. Please see [this issue][1] for details.**

Combines the above two options.

---

```
!pingif 0
!pingif never
```

Removes your ping preferences. (This has no effect on your `!away` status.)

---

You can also specify just a number or a mode to change that part of your ping preferences. If you have no ping preferences set currently, the mode will be set to `once` by default.

[1]: https://github.com/lykoss/lykos/issues/137
