# Changelog

All notable changes to `asignua/filament-chat-pro` are documented here.

## v1.29.0 - 2026-12-13

- New: panels as installed apps, all opt-in on top of Web Push:
  - `->offlinePage($view)` (config `web_push.offline_view`): each panel's worker caches that one page and shows it when a navigation fails for lack of network; nothing else is cached or intercepted. With it, every page registers the panel's worker, subscribed or not.
  - `AppPushService::send($user, $panel, $title, $body, $url, $tag)`: the host app's own pushes (not chat messages) to every subscription of the person, through the same sender; a browser switched Off gets nothing; always shown.
  - `->appBadgeUsing(fn (Model $user, Panel $panel): int)`: the installed app's icon badge, set on page load and with every push, cleared at zero.
  - `->webPush(shortName:, themeColor:, backgroundColor:, lang:)` (config keys of the same names): manifest members, plus `<meta name="theme-color">`.
- Upgrading: Composer bump, nothing to change.

## v1.28.0 - 2026-12-12

- Requires `asignua/filament-chat` ^1.25.0.
- New: `->agentMentionsRing(false)` (config `agent_messages.mentions_ring`). A mention by an agent author then rings nobody as a mention: no mention bell, toast, sound, desktop notification or Web Push, and it no longer breaks a mute; the name stays highlighted. With `->agentMessagesCountAsUnread(false)` as well, agents never ring anybody. Default unchanged.
- Upgrading: Composer bump, nothing to change.

## v1.27.0 - 2026-12-11

- Requires `asignua/filament-chat` ^1.24.0.
- New: `->agentMessagesCountAsUnread(false)` (config `agent_messages.count_as_unread`). Messages from agent authors are then left out of every unread counter and badge, start no «new messages» line and ring nobody about a new message: no bell, toast, sound, desktop notification or Web Push. A mention by an agent still rings the person mentioned. Default unchanged; the email digest keeps its own switch (`->agentMessagesInDigest()`).
- Upgrading: Composer bump, nothing to change.

## v1.26.0 - 2026-12-11

- New: `->agentMessagesInDigest(false)` (config `digest.agent_messages`). Messages from agent authors then stay out of the email digest: they are neither mailed nor counted, so a bot's «Got it, we're looking into it» alone sends nobody a mail. A person's message in the same conversation still does, listed without the bot's lines. Default unchanged; unread counters in the chat are unchanged.

## v1.25.0 - 2026-12-10

- New: `->agentRepliesClearWaiting(false)` (config `inbox.agent_replies_clear_waiting`). Agent messages then leave the support inbox state alone: a conversation keeps waiting after a bot's «Got it, we're looking into it» until a person from the team replies. `InboxService::recompute()` follows the same rule. Default unchanged (an agent message answers).

## v1.24.0 - 2026-12-10

- Requires `asignua/filament-chat` ^1.23.0. Its new `add_agent_to_filament_chat_messages` migration (`php artisan filament-chat:install`, then `php artisan migrate`) is needed only for agent messages; nothing else changes without it.
- New: agent authors. `AgentMessageService::send($conversation, ChatAgent::make('triage')->name('Triage agent')->avatar($url), $body)` posts under an agent identity (key, name, avatar) with no user account: a normal bubble with links, `@mentions` (they ring the conversation's members like any mention) and `replyTo`, always with name and avatar, direct conversations too. Nobody edits it, moderators may delete it, send limits do not apply.
- New: `->agentUsing(fn (string $key): ?ChatAgent => …)` — a current profile for a key wins over the snapshot stored on each message, so a renamed bot shows everywhere.
- In the support inbox an agent message is a team reply (clears «waiting»). Search hits, the email digest and the deletion notice name the agent instead of «Unknown user».
- Upgrading: Composer bump, the free chat's migration; nothing changes until you send an agent message.

## v1.23.2 - 2026-12-08

- Fix: apps that call `Date::use(CarbonImmutable::class)` got a TypeError in the support inbox (waiting time) and when setting a reminder. Date types are now `Carbon\CarbonInterface`, model annotations too. Requires filament-chat ^1.22.1, which has the same fix.
- The test suite also runs with immutable dates (extra CI step).
- Upgrading: Composer bump, nothing to change.

## v1.23.1 - 2026-12-04

- Fix: the Web Push routes (`/{panel}/chat-push/…`) were not registered in an app. Package discovery boots Chat Pro before Filament, which builds the panels, so the routes file found no chat panel, and `->webPush()` on the plugin had not set its switch yet. The routes are now registered once the app has booted, for every chat panel, whether `->webPush()` or `web_push.enabled` switches push on.
- Upgrading: Composer bump, nothing to change (run `php artisan route:cache` again if you cache routes). Thanks to Twinded for the report and the diagnosis.

## v1.23.0 - 2026-12-04

- Requires `asignua/filament-chat` ^1.22.
- New: Web Push — `->webPush()` sends the notification with the browser closed, on phones too. `php artisan chat-pro:vapid` prints the `.env` lines (`CHAT_PRO_VAPID_PUBLIC` / `PRIVATE` / `SUBJECT`); the new `create_filament_chat_pro_push_tables` migration stores the subscriptions; a queue worker sends them. HTTPS is required; `minishlink/web-push` comes with the package.
- A push goes to the people the bell rings: the first unread message of a conversation and every mention, even in a muted conversation, independent of database notifications. `sendSystem(notify:)` closures are honoured. The text is plain, in the recipient's locale, and a click opens the conversation in the right panel.
- Every chat panel serves its own service worker and manifest under its own path (`/{panel}/chat-push/sw.js`, `manifest.webmanifest`); nothing is registered at `/`, and a panel at the root path gets no Web Push. `->webPush(name: …, icons: …)` take a value or a `fn (Panel $panel)` closure; the defaults are the panel's brand name and favicon.
- The same «Enable notifications» bell turns it on: one subscription per browser serves all panels, logging out stops pushes to it, and no push is shown while a tab of the chat is in front (Safari, iPhone and iPad always show). iPhone and iPad need iOS 16.4+ and «Add to Home Screen»; the button shows a hint otherwise.
- Upgrading: Composer bump (needs `asignua/filament-chat` ^1.22), then `php artisan filament-chat-pro:install --migrate` (publishes and runs the migration) to use it; nothing changes until `->webPush()` is on. Thanks to Twinded for the request.

## v1.22.0 - 2026-12-03

- New: desktop notifications on a new message from someone else — the sender, the conversation and the start of the message; a click opens the conversation (in the slide-over, or on the Chat page). Each person enables them with the «Enable notifications» bell in the conversation header (the browser asks for the permission) and turns them off there, per browser. Same rules as the sound: nothing for a muted conversation or a `read_only` one, one tab of the browser shows it, one notification per conversation; none while a tab of the panel is in front of them, where the toast is. The text is read on the server after the toast's checks, never carried by the event. `desktop_notifications.enabled` / `->desktopNotifications(false)`; needs HTTPS.
- Upgrading: Composer bump, nothing to change; the bell appears in the conversation header. Thanks to Twinded for the request.

## v1.21.0 - 2026-12-03

- New: `Asignua\FilamentChatPro\Support\SystemMarkdown`, the safe Markdown renderer of system messages, public and documented for your own pages: `toHtml($markdown)` (an `HtmlString`: HTML escaped, `javascript:` / `data:` links dropped, pictures as their alt text, other sites' links in a new tab), `toText($markdown)` (one line without marks, as previews and bells show it) and `escape($text)`. The chat now draws through it, so text on a page of yours and in the chat comes out the same.
- Upgrading: Composer bump, nothing to change. Thanks to Twinded for the request.

## v1.20.0 - 2026-12-03

- New: `->systemMarkdown('chat.annonces.texte', params: ['corps'])` — the named parameters go in as Markdown instead of escaped text, for a body written by your own team. They are made as safe as the key's text (HTML escaped, `javascript:` / `data:` links dropped, pictures as their alt text); the other parameters stay text. When several calls match a key, the parameters of every match count. Previews, toasts, bells and search get them without their marks.
- Upgrading: Composer bump, nothing to change. Thanks to Twinded for the request.

## v1.19.0 - 2026-12-03

- Requires `asignua/filament-chat` ^1.21.
- New: `->systemMessageView($for, 'boucle.chat.nouveaute')` — your Blade view draws the system messages of a key (or a `*` pattern, a list, a closure of the message and conversation) inside the feed row. It gets the text plain and as safe HTML, the cover, the links, the files, the `SYSTEM_MESSAGE_AFTER` hooks (`$after`), the time and the layout.
- New: `->systemMarkdown('chat.annonces.*')` — safe Markdown in system messages (paragraphs, lists, inline code, links, tables): HTML escaped, `javascript:` / `data:` links dropped, pictures as their alt text, parameters escaped as text. Previews, toasts, bells and search get it without its marks.
- New: `->systemLayout($for, width: 'auto'|'wide'|'full', align: 'center'|'start'|'end')` — width and alignment per key or per conversation instead of the centred pill.
- New: `SystemMessageService::send(cover: …, links: [SystemLink::make($url, $label)->button(), …])` — a cover picture across the top instead of the grid, and several links or Filament buttons. `SystemFile::make($path)->alt('key')` gives a picture its alt text instead of its file name.
- Changed: Chat Pro draws system messages itself. Without any of the settings above the markup is the free chat's pill as before; its links and files are no longer printed from a `SYSTEM_MESSAGE_AFTER` hook, and the order is fixed: cover, text, the hooks, links, files, time.
- Changed: the new-message chime rings once per burst of one conversation (messages less than a few seconds apart), not once per message.
- Upgrading: Composer bump. Messages stored with 1.17's `link:` read the same. Thanks to Twinded for the request.

## v1.18.0 - 2026-12-03

- New: `->retention(days: …, keep: fn (Builder $query) => $query->where('subject_key', 'like', 'team:%'))` — conversations that `filament-chat-pro:prune-conversations` never deletes (permanent groups, announcements). The closure narrows a query of all conversations to the ones to keep; they are excluded by key, so a NULL column (direct conversations have no `subject_key`) keeps nothing by accident.
- Fixed: building the schedule asked the database whether the inbox tables exist before reading `reminders.schedule`, so every boot that resolved the scheduler queried the database, even with `->reminders(schedule: false)` or before the database exists. The schedule is now built from the config alone; `filament-chat-pro:send-reminders` still does nothing until the inbox migration has run.
- Upgrading: Composer bump. Thanks to Twinded for the reports.

## v1.17.2 - 2026-12-03

- Docs: the README's introduction and comparison cover the support inbox, pins and polls, announcements and UUID / ULID keys; the requirement reads `asignua/filament-chat` ^1.20.1. No code changes.

## v1.17.1 - 2026-12-03

- Requires `asignua/filament-chat` ^1.20.1.
- Fixed: the pinned-messages bar scrolled away with the feed instead of staying at its top, and the feed showed through its top edge. It now stays at the top on an opaque frame.

## v1.17.0 - 2026-12-02

- Requires `asignua/filament-chat` ^1.20.
- New: `SystemMessageService::send($conversation, $key, $params, files: [...], link: …, linkLabel: …)` — a system message with files (pictures in the grid and the lightbox, the usual rules and download route) and a link under its text, its label read in each reader's language. Stored in the message's transaction.
- New: `->canWriteInConversationsUsing(fn (Model $user, Conversation $conversation): bool)` makes a conversation read-only for some members (an announcements group): no composer, reactions, edits or votes, `ChatService::send()` refuses them; leaving and muting still work; system messages are not asked.
- New: `AttachmentService::attach()` also takes files on the server (a path's `SplFileInfo`, an `UploadedFile`); they are copied and left in place.
- Fixed: «Remind me» tomorrow / next Monday at 9:00 was 9:00 UTC; it is now 9:00 in the panel's timezone (`FilamentTimezone`), so «next week» set on a Sunday evening no longer skips a week. `ReminderService::remind()` stores any moment in the app's timezone.
- Upgrading: Composer bump. Thanks to Twinded for the reports.

## v1.16.1 - 2026-12-02

- Fixed: a file download and the typing channel asked `closedUsing()` only of the conversation's own panel, so a closure set on one panel did not close the files and typing of conversations that belong to another (a download answered 200). Outside any panel the chat now counts as closed when any chat panel's closure says so, as the free chat's broadcast channels already do.
- Upgrading: Composer bump. Thanks to Twinded for the report.

## v1.16.0 - 2026-12-02

- Requires `asignua/filament-chat` ^1.19 (`closedUsing()`).
- New: while a panel's `closedUsing()` closes the chat, file downloads (403) and the typing channel refuse, and the «Discussion» record action and the sound player are not rendered.
- Fixed: deleting a conversation (retention, `RecordConversations::delete()`, a merge) left its reminder bells, which still linked to it; `ReminderNotification` bells go with the chat's other bells.
- Upgrading: Composer bump. Thanks to Twinded for the reports.

## v1.15.1 - 2026-12-02

- Requires `asignua/filament-chat` ^1.18.1 (a deleted system message is shown as deleted).
- Fixed: merging two record conversations did not work the inbox's waiting state out again; `merge()` now calls `InboxService::recompute()`, so a team reply moved in after a waiting question answers it.
- Fixed: `InboxService::recompute()` skipped messages whose author's account is gone, so deleting a team account sent the conversations it had answered back to waiting. Such a message now counts as an answer.
- Fixed: deleting a system message blanked its body but kept its parameters and its texts in other languages; it now keeps only the translation key.
- Upgrading: Composer bump. Thanks to Twinded for the reports.

## v1.15.0 - 2026-12-02

- Requires `asignua/filament-chat` ^1.18 (bells carry their message's ulid; system texts in more locales).
- Fixed: deleting a message matched its bells with the author named in the deleting person's locale, so a name that depends on the language (or «Unknown user») missed the bell of a reader in another language, which kept the deleted text. Bells are now found by the message ulid they carry (free chat 1.18), whoever received them — a bell of an edited message's original text goes too; older bells are matched with the author named in the recipient's panel and language.
- New: `->polls(canCreate: fn (User $user, Conversation $c): bool)` and `->reminders(canRemind: …)` — who may open a poll or set a reminder (everyone who may write still votes). `PollService::canCreate()`, `ReminderService::canRemind()`.
- New: inbox `exclude: fn (Conversation $c): bool` — a conversation that never waits (a closed record). `InboxService::recompute($conversation)` works the waiting state out again from the messages left, counting only writers who may still see the conversation; deleting a message calls it, so a deleted answer puts the question back in the queue.
- New: `SendLimits::remaining($user, $conversation)` — for each limit that is set, the limit, the messages left and the seconds until the window resets, to warn before the refusal.
- New: search finds a system message in the free chat's `messages.system_locales` too, and shows its hit in the reader's language.
- Upgrading: Composer bump (pulls filament-chat 1.18). Thanks to Twinded for the reports.

## v1.14.0 - 2026-12-02

- Requires `asignua/filament-chat` ^1.17 (system messages, the window's `conversationList()` seam).
- New: support inbox for a team that answers record conversations — `->inbox(fn (User $user): bool, scope: fn (Builder $conversations, User $agent))`. A message from outside the team marks the conversation as waiting for a reply, one from the team answers it. Team members get list filters (waiting for a reply, claimed by me, resolved) over the record conversations they may see, member or not, and claim / resolve in the header; a new question reopens a resolved conversation. `Services\InboxService`.
- New: reminders — `->reminders()`: «remind me in an hour / tomorrow / next week» in the header, a bell at that time (`filament-chat-pro:send-reminders`, scheduled every minute unless `reminders.schedule` is false). `Services\ReminderService`, `Notifications\ReminderNotification`.
- New: saved replies — `->savedReplies(fn (User $user, Conversation $c): array)`: a composer button puts the chosen text in the composer.
- New: pinned messages — `->pins(canPin: fn (User $user, Conversation $c): bool)`: a pin in the message menu, the pinned messages (up to 10) in a bar above the feed. `Services\PinService`.
- New: polls — `->polls()`, in group and record conversations: a composer button opens the form (question, 2–10 options, one or several answers); members vote, change or take back their vote and see the counts; the author closes it. `Services\PollService`.
- New optional migrations `create_filament_chat_pro_inbox_tables` (inbox, reminders) and `create_filament_chat_pro_pins_and_polls_tables` (pins, polls). 38 new strings in all 47 languages.
- Search hits name a system message's sender «System».
- Upgrading: Composer bump; publish and run the migrations only for the new features. Thanks to Twinded for the ideas.

## v1.13.0 - 2026-12-02

- Requires `asignua/filament-chat` ^1.15 (bells built in the recipient's panel, the `startDirect` Gate ability, `titlesMatching()`, `navigationBadgeColor()`).
- New: deleting is a setting of each panel. `->deleting()` on a panel holds in that panel; a panel that does not call it follows the config (the last one that called it), as before. `keepText` stays installation-wide.
- Fixed: the digest named people and titled conversations as no panel in particular; each conversation's part is now built in the recipient's panel for it (`userName()`, `titleFor()`, links).
- Fixed: deleting a message found its bells by the author's name as the deleter's panel spells it; with several panels and per-panel `userName()`, a recipient's bell named the author differently and stayed. It is now matched with the name as each recipient's panel gives it.
- Upgrading: Composer bump (it pulls the free chat 1.15). Thanks to Twinded for the reports.

## v1.12.0 - 2026-12-01

- Fix: the host's Gate can refuse a deletion. A `Gate::before()` callback, or a policy of your own for the message model, that answers `delete` on a message with `false` (or a denied Response) now hides «Delete» and makes `MessageDeletionService::delete()` throw, for the author and for moderators alike. Before, only `Gate::allows('delete', $message)` said no; the menu and the service went on. A `true` grants nothing (use `canDeleteUsing()`).
- New: hourly send limits, `limits.per_person_per_hour` / `limits.per_conversation_per_hour` (`->sendLimits(perPersonPerHour:, perConversationPerHour:)`), on top of the per-minute ones.
- New: a person's limits (`perPerson`, `perPersonPerHour`) may be a closure, asked with the author for each message: `fn (User $user): ?int` — e.g. a tighter limit for organisation accounts only.
- New: past a long wait the composer says it in minutes (new string `error_send_limit_minutes` in all 47 languages).
- Upgrading: Composer bump only. If your Gate already denies `delete` for some messages, those can no longer be deleted from the chat either. Thanks to Twinded for the report.

## v1.11.0 - 2026-12-01

- New: retention. `retention.days` / `->retention(days:)` deletes conversations with no message for that many days, for good: messages, reactions, files, participants and the bells that link to them. Off by default; `filament-chat-pro:prune-conversations` (`--dry-run`, `--days=`) is scheduled daily at 03:30 while a period is set, unless `retention.schedule` is false.
- New: `RecordConversations::move($from, $to)`, `merge($from, $into)` and `delete($record)` — a record's conversation follows merged, replaced and deleted records. A merge moves the messages, files, participants (one row per person; nothing unread is lost) and bells, then deletes the merged conversation.
- New: `filament-chat-pro:export-messages {user} [--path=]` and `Services\MessageExport::forUser()` — what the chat holds about one person (conversations, own messages including deleted ones, file names and sizes, reactions) as JSON, for a right of access request.
- New: the `ConversationDeleted` event (`$conversation`, `$reason`: `retention`, `record`, `merged`) and `Services\ConversationDeletionService`.
- Upgrading: Composer bump only; nothing is deleted until you set a retention period. Thanks to Twinded for the ideas.

## v1.10.0 - 2026-12-01

- Requires `asignua/filament-chat` ^1.14 (the also-notify seam, `MessageEdited`).
- New: `->alsoNotifyInRecordConversationsUsing(fn (Model $record, Message $message, Collection $participants): iterable)` — people beyond the participants to ring about a message in a record conversation (moderators while none of them is in yet). Of those, people who may see the record get the bell for that message, without joining; never the author or a participant. Installation-wide.
- New: send limits, messages per minute: `limits.per_person` (one person, across conversations) and `limits.per_conversation` (one conversation, everyone); `->sendLimits(perPerson:, perConversation:)`. Off by default. Past a limit the composer keeps the text and says when to try again (new string `error_send_limit` in all 47 languages). Messages sent from code are not counted.
- New: `digest.schedule` / `->digest(schedule: false)` — the package does not put `filament-chat-pro:send-digests` on the scheduler; you run it yourself. `->digest()` also switches the digest (`digest.enabled`).
- New: the `MessageDeleted` event (`$message`, `$deleter`, `$byAuthor`, `$body`) after every deletion — with the free chat's `MessageEdited`, every moderation action can go to an audit log.
- Upgrading: Composer bump only; nothing changes until you set a rule or a limit. Thanks to Twinded for the ideas.

## v1.9.1 - 2026-12-01

- Fixed: the cap on naming unknown typers (`ProChatWindow::typerName()`) counted per conversation and started anew whenever another one was opened, so switching conversations lifted it. It is now per window: at most 50 people (was 20 per conversation), and asking about the same person in the same conversation again is not counted twice.
- With `asignua/filament-chat` 1.13.1: two first messages into a record conversation at once ring both senders, and taking a reaction back no longer brings back someone who left. Run `composer update` to get both.

## v1.9.0 - 2026-12-01

- Requires `asignua/filament-chat` ^1.13 (the read-receipts seam).
- New: `->hideReadReceiptsUsing(fn (Model $reader, Model $viewer, Conversation $conversation): bool)` — hide some readers' read status from some people: no ✓✓, no name in the hint, no live update; a hidden reader is not counted (in a group the others decide "read by all", in a direct conversation the message stays "sent"). Installation-wide.
- New: `->canWriteInRecordConversationsUsing(fn (Model $record, Model $user): bool)` — who of those who may see a record may write in its discussion. Whoever gets `false` reads it and is notified, but gets no composer and cannot react; `ChatService::send()` asks the same rule (it throws `InvalidArgumentException`), so a system account posting from code must be let through. Asked with the panel the person opens the conversation in current. Installation-wide.
- New: `->withoutRecordConversations([...])` on a panel's `ChatProPlugin` (type keys, resource or model classes): the records stay referenceable there, but nobody who opens the conversation in that panel opens, lists, mentions or is notified about it, and «Discussion» / «Discuss in chat» are hidden on the record page there; its record tokens are neither made nor accepted. The only per-panel Chat Pro setting. Thanks to Twinded for all three requests.
- Upgrading: Composer bump only; nothing changes until you set a rule.

## v1.8.0 - 2026-12-01

- Requires `asignua/filament-chat` ^1.12 (several panels, record conversations).
- New: several chat panels. Register `ChatProPlugin` on every panel that has the chat; each panel keeps its own people, references and tenancy (set on its `FilamentChatPlugin`). A chat panel without `ChatProPlugin` is refused with a clear `RuntimeException` when a Chat Pro panel (or that panel) is served; in the console it is only logged, so `migrate`, queue workers and deploys keep working.
- New: `panels.scope` / `->panelScope()`: `shared` (default) — every panel sees every conversation, and the panels need the same tenancy setup (none, the same tenant model, or a tenant resolver on each — two custom resolvers count as the same setup; a mismatch is refused at request time, logged in the console); `panel` — each panel sees the conversations started in it and those from before; needs the free chat's optional `add_panel_to_filament_chat_conversations` migration (until then every panel sees everything, with a console warning).
- New: Pro settings stay installation-wide; when two panels set the same one, the panel registered last wins, `canDeleteUsing()` too (a panel that does not set it keeps an earlier one's).
- New: links (bells, digest, record link) open the current panel when the person may chat in and access it, else the first of the free chat's `panels.home` they fit; the digest links into the recipient's panel.
- New: downloads, typing, the digest and search are judged in the conversation's panel — in the `shared` scope the one it opens in for that person (among its people, `canAccessPanel()`, the `view` ability, its guard). A person who fits no chat panel gets 403 from the download route for every id, never 404. Deleted messages' bells are found whichever panel their link points into.
- Changed: the typing channel also needs `canAccessPanel()` and the `view` ability in the conversation's panel — stricter than 1.7.
- Changed: digest recipients must be among the conversation's panel's people, allowed into it and allowed to `view` the conversation (`Gate::before()` / `after()` callbacks and `GateEvaluated` listeners are honoured); a refused row is marked as seen, so a person who regains access is not mailed about the refused period.
- New: record conversations. `RecordConversationAction::make()` (or `::applyTo($action)`) on a record page opens the record's discussion in the dock (the Chat page with the dock off) with an unread badge; the first message creates the conversation (a parallel first message joins the same one). Needs the free chat's `add_subject_to_filament_chat_conversations` migration: record conversations start working once it has run (until then the action is hidden).
- New: whoever may see the record in the panel they open it in (among its people, `canAccessPanel()`, of the tenant, the type registered there, `canView()`) reads the conversation — one who left it too, the whole history; writing, reacting or being mentioned makes a participant; "@" offers only people who may see the record, and a mention does not bring back someone who left.
- New: `record_conversations.lost_access` / `->lostAccess()`: `hide` (default) — a participant who can no longer see the record (its `canView()`, the record gone, out of the panel's people, no `canAccessPanel()`, out of the tenant, or the type not registered in that panel) loses the conversation; `read_only` — a current participant keeps it in the list and reads the history and files, but cannot write and is not notified (no bell, sound or digest).
- New: in a record conversation the header links to the record page while the viewer may open it, an empty discussion invites the first message, search hits name the record (search covers conversations one takes part in; in the `panel` scope the current panel's and those without a panel), and a reader typing before joining is named.
- New: `record_conversations.replace_discuss_action` / `->replaceDiscussAction()` (default on): the free «Discuss in chat» opens the record discussion — only once the `add_subject_to_filament_chat_conversations` migration has run; without it the free action and its form stay as they were. Both are read whenever the action is made; a host's chained calls on `DiscussInChatAction::make()` win over it. With both actions on one page you get two buttons.
- New: strings `record_discussion`, `record_start`, `record_open` in all 47 languages.
- New: the chime stays silent for a conversation the person is not notified about (a read-only record conversation), with polling too — the free chat's dock marks such news `muted`.
- Workbench: a second panel `/volunteer` (volunteers `ann@`, `ivy@example.com`) and a note view page with «Discuss in chat».
- Upgrading: one panel — nothing besides the Composer bump; «Discuss in chat» keeps its form and no record conversation exists until the subject migration runs. Several panels or record conversations: `php artisan vendor:publish --tag=filament-chat-migrations`, `php artisan migrate`, then `ChatProPlugin` on every chat panel. Existing conversations (direct and record ones) stay visible everywhere in the `panel` scope, and stay the pair's or record's one, until you stamp them (`UPDATE chat_conversations SET panel_id = 'admin' WHERE panel_id IS NULL`).

## v1.7.0 - 2026-11-30

- Requires `asignua/filament-chat` ^1.11 (UUID / ULID keys, mute).
- New: UUID / ULID user keys. The email digest, deleting one's own message, "You" in search hits and the typing names no longer assume integer keys; the test suite also runs with UUID users (`FILAMENT_CHAT_TEST_USER_KEY=uuid`, an extra CI job).
- New: a conversation muted with chat's 🔕 never chimes (the sound reads `muted` from `filament-chat-incoming`) and is left out of the email digest. A mention still reaches the bell, as in the free chat.
- Changed: the sound toggle in the conversation header is a speaker (🔈 / 🔇) instead of a bell, so it is not confused with muting the conversation; its English label is "Turn the sound off".
- Workbench: runs the chat 1.11 migrations.

## v1.6.1 - 2026-11-17

- Support e-mail is now support@asign.tech (was support@asign.in.ua).

## v1.6.0 - 2026-11-10

- Requires Filament ^5.11.2; replaced deprecated Filament API calls: none needed in code (phpstan deprecation scan clean; constraint raised).
- Laravel 13 deprecations: the workbench panel uses `PreventRequestForgery` (with a `VerifyCsrfToken` fallback for Laravel 12). Laravel 12 is still supported.

## v1.5.0 - 2026-11-01
- Requires `asignua/filament-chat` ^1.8 (multi-tenancy).
- New: multi-tenancy. Message search is limited to the current tenant's conversations (a test covers exactly that: the same people, the same word, two tenants, no leak), attachments are served only to people who still belong to the conversation's tenant, and the typing channel carries the tenant (`filament-chat.tenant.{tenant}.conversation.{ulid}`). Deleting a message tells the members on the tenant's channel. Without tenancy nothing changes.
- Fixed: a download is decided by the conversation's own tenant even when the current tenant (resolver mode) is another one. Host code outside a tenant route must use `Tenancy::forTenant()` / `unscoped()` from chat 1.8 (see its README).
- Security (review): search returns nothing on a tenancy page without a tenant (fail closed); the broadcast auth and download requests, which carry no tenant, decide by the conversation's own tenant (an own tenancy needs `->authorizeTenantChannelUsing()` from chat 1.8 for typing and downloads); no read of missing tenant columns under strict models.

## v1.4.0 - 2026-10-25
- Requires `asignua/filament-chat` ^1.7 (presence).

- Docs: the Free or Pro table lists presence (online dot, last seen), new in `asignua/filament-chat` 1.7. No code change; the full suite passes against it.

## v1.3.0 - 2026-10-25

- Added: right-to-left support (Persian…): the lightbox flips its chevrons and swaps the ←/→ keys, the "1 / 2" counter keeps its order, search hits and the typing line use `dir="auto"`. Needs the matching `asignua/filament-chat` release for the rest of the window.
- Tests: a guard keeps physical `left`/`right` utilities out of the views.
- Added: Persian (`fa`) and 36 more interface languages, matching the free chat: `bg bs ca cs da el et eu fi ga hr hu is lb lt lv mk mt nb pt ro sk sl sq sr_Latn sr_Cyrl sv be kk ky tg tk uz az hy ka`. Plural strings carry as many forms as Laravel picks for the language (one for `sr`, `kk`, `ky`, `tg`, `uz`, `az`, `ka`).
- Tests: the translations test now discovers locales from the folder and checks the number of plural forms.

## v1.2.0 - 2026-10-13

- Added: a new-message chime (Web Audio, or your file in `sound.url`), also in a background tab, one tab per browser, muted per browser from the conversation header. Needs `asignua/filament-chat` `^1.5` (the `filament-chat-incoming` event).
- Added: the email digest of messages left unread for `digest.after` minutes — one queued mail per person, never twice about the same messages; `filament-chat-pro:send-digests`, scheduled by the package. New migration `add_digest_to_filament_chat_participants`.

## v1.1.0 - 2026-10-09

- Added: attachment hook points for add-ons: `Support\AttachmentHooks` + `Enums\AttachmentHook` (`LIGHTBOX_ACTIONS` once per message in the lightbox caption, `THUMBNAIL_AFTER` inside each picture's thumbnail). The lightbox items now carry the attachment `ulid`. Nothing changes while no hook is registered. Chat Pro's own registry, so no newer `asignua/filament-chat` is required.
- Added: `Events\AttachmentDeleted`, fired for each attachment removed with its message.

## v1.0.1 - 2026-10-08

- Licence: the commercial licence terms (LICENSE.md), prices in the README, screenshots and a cover in `art/`.
- Efficiency/fix: deleting a message no longer loads every chat bell of the conversation: a SQL prefilter on the stored (JSON-escaped) body plus the conversation ulid and chat types, iterated with `lazyById()`, notifiables eager-loaded, locale list and title patterns memoized per `delete()`. A (host-overridden) title template without `:who` is skipped, so it can no longer delete another author's identical-body bell.
- Fix: deleting a message finds bells written in another locale (sender's request locale or the recipient's `preferredLocale()`): the free chat's lang directory was resolved one level too high (`src/resources/lang`), so only the app/fallback locale was tried. It now comes from the translator's `filament-chat` namespace hint (fallback: the package root), plus host overrides in `lang/vendor/filament-chat` and the recipient's preferred locale.
- Fix: `DB::afterRollBack()` is used only where the framework has it (early Laravel 12.x); a failed disk write (`storeAs()` returning `false`) now refuses the message with a notification instead of saving an attachment row for a missing file (new `error_store` string, all ten locales).
- Fix: the bell author check is an exact match of the free chat's title templates (all locales, `:title` = anything), not a substring: a group title containing the author's name or a longer name (`Ann`/`Anna`) no longer deletes another author's bell.
- Fix: deleting a message removes its own bell notifications by identity, with no time windows (they deleted the bells of other messages: a reply in the same second, a later mention inside the edit window). A bell goes only if it is a chat notification type, addressed to a member, linked to this conversation, its title names the message's author and its body equals the message's current preview exactly. Safe-side limits: the bell made by the ORIGINAL text of an edited message (not stored anywhere) and a bell of an author renamed since stay; an identical text by the same author in the same conversation is also removed. Owner follow-up: the clean fix is to add the message ulid to the free filament-chat notification data (`NewMessageNotification`/`MentionNotification`); then match on it and drop these limits. A moderator who left a group cannot delete messages written after leaving.
- Fix: an upload still running when the conversation changes is cancelled in the browser (every running batch, through the component's `$wire` resolved in `init()`: the lazy `$wire` proxy looks its component up on the first property read, too late in `destroy()`) and refused on the server (the server guard remembers only the last conversation left, so after A-B-A a file of an upload that survived is dropped rather than attached); Send stays blocked until every running batch has finished.
- Fix: the Pro window/model check runs again in `boot()`, so plugin order no longer lets a custom class slip past it.
- Hardening: the stored file's extension comes from the sniffed content type; a client extension such as `.php`/`.html`/`.svg` is never kept.
- Efficiency: window search loads only ulids (`MessageSearchRepository::searchUlids()`); `path` of the attachments table is indexed (edit the create migration; hosts that already migrated can add `$table->index('path')`).
- Docs: README paste behaviour matches the code.

## v1.0.0 - 2026-10-07

First release. Requires `asignua/filament-chat` `^1.3`.

- Attachments: the paperclip, drag & drop, several files, upload progress, preview chips with a remove button; messages may be only files. Private disk, limits (size, count, allowed extensions and sniffed content types). Thumbnails and a keyboard-driven lightbox for pictures, cards for other files. Delivery route with a conversation-membership check; only raster images inline, everything else a download with `nosniff` and a sandbox CSP.
- Clipboard paste of screenshots and files into the composer (`screenshot-YYYYMMDD-HHMMSS.png`); text paste is untouched.
- Deleting own messages (soft delete, optional time window, `canDeleteUsing()` for moderators, `Gate` ability `delete`); the files are removed and the members' feeds refresh.
- Typing indicator over a private whisper channel (real-time only).
- Message search across all conversations and inside the open one.
- Hardening: deleting erases the text, record reference, mentions and the bell notifications (`delete.keep_text` for audit hosts); downloads need a chat user allowed into the panel; content types are sniffed with libmagic from the first 8 KB of the temp stream; files are written and removed in step with the transaction (`filament-chat-pro:prune-orphans`); pending files are dropped when the conversation changes; Send is blocked during an upload; search runs only when the term changes.
- Ten languages, dark mode, a Boost skill and guideline, `filament-chat-pro:install`.
