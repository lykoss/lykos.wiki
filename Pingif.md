> **Notice:** On May 27, 2015, after 1 week of deprecation notice, the `!ping` command has been removed. This means `!pingif`'s `!ping`-related options have been removed too. See also: [issue #137][1]

The `!pingif` command makes the bot ping you when a certain number of players is reached. It will not ping you if you are `/away`.

Additionally, in order to avoid flooding the channel, the bot will wait 10 seconds after the last join before triggering the ping. Also, the ping will not be repeated if players quit then rejoin and the threshold is reached again.

# Usage

```
!pingif [number of players]
```

## Examples

```
!pingif 7
```

Pings you when there are at least 7 players joined.

---

```
!pingif 0
!pingif never
```

Removes your ping preferences, meaning you won't be automatically pinged by the bot anymore.

[1]: https://github.com/lykoss/lykos/issues/137
