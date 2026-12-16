# Game Price Watch — Support

**Game Price Watch** is a Stream Deck plugin that watches Steam game prices on your keys. Set a target price or a discount threshold, and the key blinks with a DEAL! badge when the price gets there. Press the key to open the store page.

This page is the support site for the plugin. If something does not work, please check the FAQ below first, then open an Issue in this repository.

> **Unofficial plugin.** Game Price Watch is not affiliated with, endorsed by, or sponsored by Valve or Steam.

## Actions

### Price Watch (one key = one game)

- Paste a Steam store URL (or just the app ID).
- Optionally set a **target price** (in the store region's currency) and/or a **discount threshold %**. You are alerted when either is reached. Leave both empty to be alerted on any sale.
- Choose the store region (`cc`, default `jp`) and the check interval (15 / 30 / 60 / 180 / 360 minutes).
- The key shows the game name, current price, the regular price struck through while on sale, and a `-XX%` badge.
- When your target is reached, the key gets a bold red frame, blinks for about 30 seconds, and can play an alert sound.
- Press the key to open the store page and clear the alert. You will be alerted again if the price drops further, or after the deal ends and comes back.
- Free games show `FREE`, unreleased games show `SOON`, and unknown app IDs show `ERROR / BAD ID`.

### Multi Watch (up to 8 games on one key)

- Register up to 8 games, each with its own optional target price / discount threshold. Region and interval are shared.
- The key shows how many games are being watched (`WATCH ×N`) and how many are on sale.
- When any game reaches its target, the key alerts you with a `DEAL!` badge (plus `+n` when several reached).
- Each press opens the store page of the next game that reached its target and clears that one. With none reached, pressing opens your games in order.

No account, sign-in, or API key is required. Windows 10+ and macOS 12+ are supported, with Stream Deck 7.1 or later.

## FAQ

**The key shows ERROR.**
The price could not be fetched. `NET` means a network problem, `HTTP …` means the store endpoint answered with an error (429 is rate limiting), and `BAD ID` means the app ID does not exist or has no store page. Watching continues and recovers automatically; after failures the plugin waits longer between checks.

**The price on the key differs from the store.**
The key shows the price at the last check, for the region you selected. Sales end, and regional prices differ. Always confirm the price on the store page before buying.

**Can it watch DLC, bundles, or editions?**
No. Only the base game's standard price is watched.

**Why is there no sound when Stream Deck starts?**
If a target is already reached at startup, the key blinks but stays silent, so restarting does not make noise every time. Changing the key's settings does play the sound when the target is reached.

**Is this an official Steam plugin?**
No. Prices are fetched from an unofficial store endpoint (`store.steampowered.com/api/appdetails`), which can change or stop working without notice.

## 日本語

Steamのゲーム価格をStream Deckのキーで見張るプラグインです。目標価格や割引率を設定しておくと、到達したときにキーがDEAL!表示で点滅して知らせます。キーを押すとストアページが開きます。まとめ監視では最大8本を1キーで見張れます。

非公式プラグインです。Valve / Steamとは無関係で、承認や提携を受けたものではありません。価格は非公式のストア経路から取得するため、予告なく動かなくなる可能性があります。購入前にはストアページで価格を確認してください。

不具合や要望は、このリポジトリの Issue へお願いします（日本語で大丈夫です）。
