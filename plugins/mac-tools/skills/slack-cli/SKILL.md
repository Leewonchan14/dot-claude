---
name: slack-cli
description: Use when reading or acting on the Slack desktop app from the command line with `slackctl` — unread conversations, messages of a channel or DM including older history (scrolls back by count or date), threads (by ts or message link, also old ones), search (Slack's own search, in one channel or DM, from one person, by date), the Threads view, Activity notifications (list, open, mark read/unread), reminders (To-dos and /remind list; create, complete, clear, delete), scheduled messages (list, schedule at an exact minute up to 120 days ahead, reschedule, delete), sending, thread replies, editing your own messages, forwarding. Works through macOS Accessibility without bringing Slack to the front. Triggers: "슬랙", "Slack 메시지", "안 읽은 메시지", "슬랙 알림", "예약 메시지", "스레드 답장", "슬랙 리마인더", "리마인드", "지난 대화", "슬랙 검색", "채널에서 검색", "언급된 적", "slack search", "slack unread".
metadata:
  version: "0.3.0"
  date: "2026-12-10"
---

# slack-cli (`slackctl`)

`slackctl` drives the running Slack desktop app through the macOS Accessibility API: it reads what
Slack renders and clicks, types and opens menus inside it. Clicks are AX actions and keystrokes are
posted only to Slack's process, so **Slack stays in the background and the mouse does not move**.

- Command: `slackctl` (`~/.local/bin/slackctl` → `scripts/slackctl` in this skill)
- Code: `scripts/slackctl` (Python CLI), `scripts/slack_ax.swift` (AX helper, compiled with `swiftc`
  on first run into `~/Library/Caches/slackctl/`)

## Preconditions

1. Slack is running **with its window open** (minimized or behind other apps is fine; a closed window is not).
   If `slackctl` says "no Slack window is open", ask the user to open Slack's window.
2. The terminal running the agent has **Accessibility** permission (System Settings → Privacy & Security → Accessibility).
3. `swiftc` is available (Xcode Command Line Tools) for the first run.

## Commands

| Command | Access | Purpose |
|---|---|---|
| `slackctl status` | read | Current Slack view and "N new items" |
| `slackctl unread` | read | Conversations with unread messages (+ Threads) |
| `slackctl channels [--unread]` | read | Sidebar conversations: name, kind, id |
| `slackctl read <conv> [-n 20] [--since D] [--until D]` | read | Messages with time, sender, text, ts, reply count, reactions; scrolls back for older ones |
| `slackctl thread <conv> <ts> [--no-web]` / `slackctl thread <link>` | read | Every message of a thread, also old ones (scrolls back to the parent; then Activity, then the web client) |
| `slackctl search ["words"] [--in <conv>] [--from <person>] [--since D] [--until D] [--threads] [--recent] [-n 20]` | read | Slack's own search: matches with time, conversation, sender, text, `channel`/`ts`/`thread` (also thread replies) |
| `slackctl threads [-n 15] [--unread]` | read* | Threads you are in (Home → Threads) with the latest replies; ● = new replies |
| `slackctl read\|thread … --who` | read | Same, plus who reacted (Slack web client in ego-browser) |
| `slackctl reactions <conv> <ts> [--thread <parent-ts>]` | read | Who reacted to one message, per emoji (ego-browser) |
| `slackctl activity [--unread] [--tab all\|dms\|mentions\|threads] [-n 30]` | read | Notifications (Activity): item id, ● unread, and where it points (`channel`, `ts`, `thread`) |
| `slackctl activity open <item-id>` | state | Open what a notification points to and print it (thread or conversation); marks it read |
| `slackctl activity mark <item-id> read\|unread` | state | Mark one notification read/unread |
| `slackctl reminders [--completed] [--todos-only\|--list-only]` | read | To-dos (reminders with due time, saved messages) and `/remind list` (recurring and channel reminders) |
| `slackctl remind <me\|@person\|#channel> "<what>" "<when>" --yes` | write | Create a reminder with Slack's `/remind` (sent from your DM with yourself) |
| `slackctl reminders complete\|clear <to-do id> --yes` | write | Complete or clear a To-dos item |
| `slackctl reminders delete <n\|text> --yes` | write | Delete a recurring/channel reminder from `/remind list` |
| `slackctl scheduled` | read | Scheduled messages |
| `slackctl send <conv> "<text>" [--thread <ts>] --yes` | write | Send a message or a thread reply |
| `slackctl schedule <conv> <when> "<text>" --yes` | write | Schedule for an exact minute, today or up to 120 days ahead |
| `slackctl scheduled reschedule <n\|id> <when> --yes` | write | Change a scheduled time |
| `slackctl scheduled delete <n\|id> --yes` | write | Delete a scheduled message |
| `slackctl edit <conv> <ts> "<text>" [--thread <parent-ts>] --yes` | write | Edit one of your messages |
| `slackctl forward <conv> <ts> --to <name\|@me> [--comment "…"] --yes` | write | Forward a message |
| `slackctl react <conv> <ts> <emoji> [--thread <parent-ts>] [--remove] --yes` | write | Add or remove your emoji reaction |

- `<conv>`: channel name (`general`, `#general`), person (`@alex`, prefix match), `@me` for your own DM, or an ID (`C…`/`D…`).
  `read` and `thread` also take a Slack message link (`https://….slack.com/archives/C…/p1700000000123456?thread_ts=…`).
- `search --in` takes a channel (`kr-dev`, `#kr-dev`), a person for your DM with them (`@Matthew Kang`, `Matthew`), or `@me`;
  `--from` a person or `@me`. Words take Slack's search syntax (`"exact phrase"`, `-word`, `has:link`). Without words,
  `--in`/`--from` list everything there. Results are `read`able: pass `channel`+`ts` (or `thread`) to `thread`/`read`.
- Dates for `--since`/`--until`: `YYYY-MM-DD`, `MM/DD`, `'MM/DD HH:MM'`, `today`, `yesterday`, `3d`, `12h`, `2w`, or a ts.
  `--since` alone reads everything since then; add `-n` to keep only the newest N.
- `<when>` for `schedule`: `HH:MM`, `'H:MM PM'` (today), `'tomorrow 09:00'`, `'mon 09:00'` (next Monday),
  `'YYYY-MM-DD HH:MM'`, `'MM/DD HH:MM'`, `+30m`, `+2h`, `+1d`.
- `<when>` for `remind` is Slack's own `/remind` wording: `'at 3pm'`, `'tomorrow at 9am'`, `'in 20 minutes'`,
  `'every weekday at 9:30am'`, `'on December 24'`. The result shows Slackbot's answer (`created: false` when it did not understand).
- `<ts>`: the message timestamp `slackctl read`/`thread` prints (`ts=1700000000.123456`).
- `<emoji>`: the emoji name as in Slack's picker, with or without colons (`white_check_mark`, `:eyes:`, `+1`; `thumbsup` also matches `+1`). Custom emoji work too.
- Reactions in `read`/`thread` print as `reactions: :white_check_mark: 4 (you), :eyes: 1`. `(you)` means you reacted;
  with `--json` each message has `reactions: [{emoji, count, me}]`. Names come from Slack's labels with spaces
  turned into `_`, so a few differ from the shortcode (`blob-no` reads `blob_no`).
- Write commands without `--yes` only print what they would do. `--json` on any command.

## Rules

- **Run slackctl commands one at a time** (sequentially, never in parallel or in the background). They all
  drive the one Slack window. A second command waits for the first (a lock in `~/Library/Caches/slackctl/lock`,
  "waiting for another slackctl to finish" on stderr) and gives up after 5 minutes.
- Reads, `threads`, `activity open` and `activity mark` need no confirmation (`threads` and `activity open` can mark things read).
- **Before any write (send, schedule, reschedule, delete, edit, forward, react, remind, reminders complete/clear/delete), show the user the exact
  conversation, time and text and get an explicit OK**, unless the user's message already gave the exact
  text and target. Then run with `--yes` and report what Slack shows afterwards.
- Write in the language of the conversation. English speakers get English; if the
  user dictates Korean for an English thread, translate it and show the translation first.
- Do not bring Slack to the front, do not move the mouse, and do not use `open slack://…` deep links
  (they activated Slack once). After a command, leave Slack on whatever view it ended on; do not
  navigate back to a previous channel.
- Never post in a channel when the user asked for a thread reply. Thread replies are not also sent to the channel.

## Limits

- Slack renders only about 10 messages of a list at a time. `read` (with `-n` or `--since`), `thread`, and the
  message lookup of `edit`/`react`/`reactions`/`forward` scroll back for older ones: they focus the oldest
  rendered message and send PageUp to Slack's process (only after the message reports AXFocused, since a key in
  the sidebar would switch conversations), falling back to AXScrollToVisible, and merge the windows by ts. About
  10 messages per step and ~1.5 s per step: a week of a busy channel takes 20–40 s. `--max-scroll` (default 60)
  caps it. Afterwards the conversation is scrolled back to its newest message. If Slack's view changes while
  scrolling, the command stops with an error instead of reading another conversation. `reachedStart` means the
  start of what Slack shows (the conversation's beginning, or the free plan's 90-day limit).
- Opening a conversation from the background does not mark it read in Slack.
- `search` types into Slack's top-bar search box (`after:`/`before:` for the dates, `after:2000-01-01` when there
  are no words, since Slack needs some query) and opens the results page. `--in`/`--from` are set with the page's
  In / From filter pickers (a typed `in:@First Last` is not understood when the name has a space). The pickers are
  multi-select and keep earlier picks and typed text, so slackctl presses "Clear all", deletes the old text, types
  the name, checks the box shows it, picks the one option whose name equals it (or the only one starting with it),
  and closes the picker with Escape. A name with no single match fails and lists what Slack offered. Each result's
  time link carries the message URL, which gives `channel`, `ts` and `thread`. About 8 s per search plus ~1 s per
  10 more results (`-n`, `--max-scroll` 15). Leaves Slack on the search page. `--recent` sorts by Newest.
- `schedule` and `reschedule` check Slack's own limits before touching Slack: the dialog allows today through
  today + 120 days, and marks a time less than about 4 minutes ahead invalid (measured: 211 s rejected, 269 s
  accepted), so slackctl asks for at least 5 minutes. The date is picked in the dialog's calendar (its field does
  not take typed text).
- `forward --to` can only pick from Slack's suggestion list (recent conversations), because typed search text
  does not reach Slack's search. If the target is missing, the command lists what was offered.
- `thread` opens a thread from its parent in the channel view, scrolling the channel back to the parent
  when it is older than what is rendered (the parent's ts tells how far). Only if that fails (the ts is a reply,
  or the history limit) does it press the thread's Activity notification (`thread_v2-<C>-<ts>`, or a mention
  in it), which **marks that notification read**, and then, read only, open the thread in the Slack web client
  in ego-browser (`(via web client)`; `--no-web` turns that off). `send --thread`, `edit --thread`,
  `react --thread` and `forward --thread` use the first two steps only. Long threads are scrolled up to the
  parent, so every reply is listed.
- `threads` opens Slack's Threads view, which shows only the latest replies of each thread and **marks the
  threads you view there read**. Use `thread <channel> <thread>` for the whole thread.
- `activity` shows ● for unread items ("New …" labels). Slack's Activity filters ("Filters, N active") apply.
  Item ids encode where they point; `activity open` presses the item like a click (marks it read).
- Reminders: To-dos lists reminders and "remind me about this" messages with due time; ids are
  `<C>-<ts>_<due>` or `S…_<due>`. Recurring and channel reminders appear only in `/remind list`, which
  `reminders` runs in your DM with yourself (Slackbot's answer is visible only to you) and closes again.
  Reminder text cannot be edited: create the new one, check it, then delete the old one.
- A slash command sent with `send` (`/remind …`) is not posted as your message; `send` waits for Slackbot's
  answer and prints it as `slackbot`.
- Clicks target elements by index in the AX tree plus the text they must still have (`i:<n>=<text>`), so a
  press never lands on whatever moved into that index while Slack re-rendered; the element is looked up again
  when it is unique, otherwise the command stops and asks to run it again.
- Thread pane AX ids keep the `<C>-<ts>` prefix of the first thread Slack opened, so a thread is matched by
  its parent's row id ending in `-thread-list-Thread_<ts>`, not by the prefix.
- `edit` / `forward` / `send --thread` / `react` scroll back to the target message when it is not rendered.
- Who reacted is not in the desktop app's AX tree: Slack shows the names only in a hover tooltip, which AX
  cannot open (focus and mouse-moved events posted to Slack's pid do not trigger it). `--who` and `reactions`
  therefore open the same conversation in the Slack web client (`app.slack.com/client/<team>/<channel>`) in a
  short-lived ego-browser task space, hover each reaction pill with CDP input (the real mouse does not move),
  read the tooltip ("A, B and You reacted with :emoji:", which also gives the exact shortcode) and close the
  space. Needs ego-browser with Slack signed in; about 10 s per call. It reads no token or cookie.
  Viewing a channel in the web client may mark it read. The team id is cached in `~/Library/Caches/slackctl/team`.
  Do not open `<workspace>.slack.com/archives/…` links there: they redirect to a `slack://` deep link.
- `react` adds a new emoji through the message's "Add reaction…" picker search. Slack's search does not match
  Hangul custom emoji names, so those can be picked only when they are in your frequently used emoji.
  An unknown name fails and lists what the picker shows.
- Slack UI changes can break the selectors (DOM classes such as `p-channel_sidebar__channel`, `ql-editor`,
  `p-schedule_message__time_picker`). Update them in `scripts/slackctl` when that happens.

## Recipes

```bash
slackctl unread                                   # 안 읽은 대화
slackctl activity --unread                        # 안 읽은 알림
slackctl read general -n 10                       # 최근 메시지 10개
slackctl read general --since 12/01 --until 12/03 # 기간으로 지난 대화 읽기
slackctl read @alex -n 100                        # DM 최근 100개 (스크롤)
slackctl thread general 1700000000.123456         # 스레드 전체 (오래된 것도)
slackctl thread 'https://x.slack.com/archives/C0123/p1700000000123456'   # 링크로 스레드
slackctl threads --unread                         # 새 답글이 있는 스레드
slackctl search 2FA --in kr-dev                   # 채널에서 검색
slackctl search docs --in '@Matthew Kang' -n 5    # DM에서 검색
slackctl search 배포 --in kr-dev --since 11/30 --until 12/04   # 기간 검색
slackctl search --in kr-dev --from InJung --recent -n 10       # 특정 사람이 쓴 최근 메시지
slackctl search '"release note"' --in '#general' --threads     # 스레드 답글만, 정확한 문구
slackctl activity --unread                        # 안 읽은 알림 (● 표시, channel/ts/thread 포함)
slackctl activity open thread_v2-C0123-1700000000.123456                 # 알림이 가리키는 곳 열어 읽기
slackctl reminders                                # To-dos + /remind list
slackctl remind me "PR 리뷰" "tomorrow at 9am" --yes
slackctl remind '#general' "주간보고 작성" "every Friday at 10:30am" --yes
slackctl reminders delete 2 --yes                 # /remind list 2번 삭제
slackctl reminders complete Sa0ABCDEF_1700000000 --yes
slackctl schedule @me 'tomorrow 09:00' "text" --yes
slackctl send general "Thanks!" --thread 1700000000.123456 --yes
slackctl reactions general 1700000000.123456      # 누가 어떤 이모지를 눌렀는지
slackctl read general -n 10 --who                 # 최근 메시지 + 리액션 누른 사람
slackctl react general 1700000000.123456 white_check_mark --yes          # 이모지 달기
slackctl react general 1700000000.123456 eyes --remove --yes             # 내 이모지 빼기
slackctl react general 1700000000.234567 +1 --thread 1700000000.123456 --yes   # 스레드 답글에
slackctl scheduled reschedule 1 14:30 --yes
```
