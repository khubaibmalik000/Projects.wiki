# MySQL Uptime Watchdog

A lightweight bash daemon (`mysql_watchdog.sh`) that continuously pings a MySQL/MariaDB server and sends Telegram alerts the moment it goes down — and again when it recovers. The entire mechanism fits in about 40 lines, which is the point: this is meant to be a dependency-free, drop-in check that doesn't require standing up Prometheus/Alertmanager or any external monitoring stack just to know "is the DB up right now."

## The state machine, and why it exists

```bash
STATE="UNKNOWN"

while true
do
    mysqladmin ping -h $HOST -P $PORT --silent
    STATUS=$?

    if [ $STATUS -ne 0 ]; then
        if [ "$STATE" != "DOWN" ]; then
            send_telegram "🚨 CRITICAL: MySQL is DOWN"
        fi
        STATE="DOWN"
    else
        if [ "$STATE" = "DOWN" ]; then
            send_telegram "⚠️ ALERT: MySQL HAS RESTARTED"
        fi
        STATE="UP"
    fi

    sleep 15
done
```

The `if [ "$STATE" != "DOWN" ]` / `if [ "$STATE" = "DOWN" ]` checks are the entire point of tracking `STATE` at all. Without them, a naive version of this script would send a Telegram message on *every single failed ping* — with a 15-second poll interval, that's up to 4 alerts a minute for as long as the outage lasts, which would make the channel useless during exactly the incident you need it for. By only alerting on the *transition* (`UP→DOWN` or `DOWN→UP`), the script sends exactly two messages per outage: one when it starts, one when it ends — regardless of how long the outage lasts.

`STATE="UNKNOWN"` as the initial value is a small but deliberate detail: on the very first loop iteration, if the DB happens to be up, the `else` branch's `if [ "$STATE" = "DOWN" ]` is false (state is `UNKNOWN`, not `DOWN`), so no spurious "HAS RESTARTED" message fires just because the watchdog itself started up while the DB was already healthy.

## What `mysqladmin ping` actually checks

`mysqladmin ping --silent` does a real network round-trip to the server and checks it responds — not just that port 3306 is open (a `nc -z` style check could pass while the DB process itself is unresponsive or overloaded). `$?` (the exit status) is the entire signal the script depends on: `0` means the ping succeeded, anything else means it didn't, and the script doesn't need to parse output or handle multiple failure modes differently.

## Telegram delivery

```bash
send_telegram() {
    curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
    -d chat_id="$CHAT_ID" \
    -d text="$1" > /dev/null
}
```

A single `curl` call to the Telegram Bot API, with `-s` (silent) and output redirected to `/dev/null` — the script doesn't check whether the Telegram send itself succeeded. That's a real gap worth knowing: if Telegram is unreachable (network issue on the monitoring host, revoked bot token) during an actual DB outage, the watchdog fails silently on the one alert that matters most, with nothing in the script surfacing that failure.

## Gotchas and failure modes

- **No alerting-of-the-alerter.** If the watchdog process itself dies (OOM-killed, host reboot, `screen`/`nohup` session lost), there's no external check that notices — the alerting mechanism has no self-monitoring. Running it under `systemd` with `Restart=always` closes part of this gap; a genuinely robust setup would pair it with something that pages if the watchdog process itself stops.
- **Fixed 15-second poll, fixed 2-message-per-transition model** means there's no distinction between a 15-second blip and a 3-hour outage — both produce exactly one DOWN alert and one recovery alert. That's a reasonable tradeoff for simplicity, but it means very short flaps still generate a full alert pair.
- **Credentials are hardcoded placeholders** (`BOT_TOKEN`, `CHAT_ID`) at the top of the script, not environment-variable-driven — fine for a single-host, single-DB setup, less convenient if you want to run several watchdog instances against different databases with different alert destinations.

## How to run this

```bash
chmod +x mysql_watchdog.sh
./mysql_watchdog.sh &
```

Intended to run persistently under `systemd`, `screen`, or `nohup` so it survives session disconnects and (with `systemd`) can be configured to restart automatically if it crashes.

## Configuration

| Variable | Description | Default |
|---|---|---|
| `HOST` | Database host to ping | `127.0.0.1` |
| `PORT` | Database port | `3306` |
| `BOT_TOKEN` | Telegram bot token (from BotFather) | placeholder |
| `CHAT_ID` | Telegram chat/channel ID to notify | placeholder |

## Requirements

`mysqladmin` client · `curl` · a Telegram bot token and target chat ID

---
[[Home]]
