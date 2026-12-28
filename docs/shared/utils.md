# utils.lua

`shared/utils.lua` controls the bulletin board, leaderboard and dispatch log in the EMS menu.

## Config.Bulletin

A list of posts. Four sample posts are included. Pinned posts appear first, then the newest.

| Field | Description |
| --- | --- |
| `id` | Unique ID. |
| `pinned` | `true` keeps the post at the top. |
| `priority` | `info`, `alert` or `normal`. |
| `title` | Post title. |
| `author` | Author shown on the post. |
| `postedAt` | Date in `YYYY-MM-DD` format. |
| `body` | Post text. |

## Config.Leaderboard

| ID | Label | Column | Format |
| --- | --- | --- | --- |
| `lives_saved` | Lives saved | `lives_saved` | `number` |
| `money_earned` | Career earnings | `money_earned` | `money` |
| `xp` | Experience | `xp` in `mtl_med_levels` | `number` |
| `calls_completed` | Calls completed | `calls_completed` | `number` |

Columns come from `mtl_med_statistics` unless `table` is set. Each category shows the top 20 players.

## Config.DispatchLogLimit

| Option | Default | Description |
| --- | --- | --- |
| `Config.DispatchLogLimit` | `40` | Number of activity entries shown in the dispatch log. |
