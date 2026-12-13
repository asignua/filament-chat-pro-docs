# Filament Chat Pro

> **Documentation only.** Filament Chat Pro is a commercial plugin: this public repository holds its
> documentation, changelog and licence terms. The package itself is installed from the private Composer
> repository you get with a licence — [buy one on Anystack](https://checkout.anystack.sh/filament-chat-pro).
> Questions: support@asign.tech.

[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

<img class="filament-hidden" src="https://raw.githubusercontent.com/asignua/filament-chat-pro-docs/main/art/cover.jpg" alt="Filament Chat Pro">


The paid add-on for [Filament Chat](https://github.com/asignua/filament-chat), the team chat for Filament 5 panels. It turns the
chat into a place where work happens: **send files** (drag & drop, the paperclip, **paste a screenshot** straight from the
clipboard), look at pictures in a **lightbox**, **delete your own messages**, see **«Olga is typing…»** and **search every
message** you have ever been part of. It runs the chat on **several panels** and gives every record a **discussion** of its
own that everyone who may see the record can read. A team answers those discussions from a **support inbox** (waiting,
claim, resolve, reminders, saved replies); groups get **pinned messages** and **polls**; and an **announcements** group can
carry system messages with pictures and a link, read-only for its members. Integer, UUID and ULID keys all work.

It is built on the free chat's extension seams — a window subclass, render hooks and a few protected methods — not on a fork, so
the free package keeps updating on its own. Dark mode, RTL locales supported, 47 languages, and every feature is a switch.

## Free or Pro?

| | [Chat](https://github.com/asignua/filament-chat) (free, MIT) | [Chat Pro](https://github.com/asignua/filament-chat-pro-docs) (€69 / €169) |
| --- | :---: | :---: |
| Direct messages and groups, @mentions, editing, reactions, replies, read receipts | ✓ | ✓ |
| Chat page, top-bar slide-over that can be pinned next to any page, unread counters and bell | ✓ | ✓ |
| Record references: drop a link to a panel record and it becomes a card | ✓ | ✓ |
| Real time over Reverb / Pusher / Ably, or polling | ✓ | ✓ |
| Presence: green "online" dot and "last seen", real time or polling | ✓ | ✓ |
| Multi-tenancy: separate chats per Filament tenant (or your own tenancy) | ✓ | ✓ |
| Integer, **UUID and ULID** user and record keys | ✓ | ✓ |
| System messages: no author, shown in each reader's language, sent from your code | ✓ | ✓ |
| Close the chat for a request (an admin acting in a panel on someone's behalf) | ✓ | ✓ |
| RTL, dark mode, 47 languages | ✓ | ✓ |
| Several chat panels (each with its own people, references and tenancy), shared or per-panel conversations | one panel | ✓ |
| Record conversations: one discussion per record for everyone who may see it, from a button on the record page; read-only for whom you choose, or not opened in a panel | | ✓ |
| Hide read receipts from some people (who sees that whom has read) | | ✓ |
| Moderation: ring moderators about record discussions, send limits, audit events for deletions | | ✓ |
| Retention, record discussions following merged or deleted records, a person's data export | | ✓ |
| Support inbox for record discussions: waiting for a reply, claim, resolve; reminders; saved replies | | ✓ |
| Pinned messages and polls | | ✓ |
| Announcements: system messages with files and a link, groups read-only for their members | | ✓ |
| Agent authors: a bot posts under its own name and avatar, no account needed | | ✓ |
| File attachments: drag & drop, paperclip, **paste a screenshot** from the clipboard | | ✓ |
| Image lightbox, one-click file download | | ✓ |
| Delete your own messages | | ✓ |
| "Olga is typing…" indicator | | ✓ |
| Search every message across your conversations | | ✓ |
| New-message sound (built-in chime or your file) | | ✓ |
| Desktop notifications: sender, conversation and the start of the message | | ✓ |
| Web Push: notifications with the browser closed, on phones too | | ✓ |
| Panels as installed apps: offline page, icon badge, your own pushes | | ✓ |
| Email digest of unread messages | | ✓ |

Chat Pro is an add-on: it requires the free package and builds on its extension seams, so conversations and settings carry over.

## Screenshots

![A conversation with images, files and a deleted message](https://raw.githubusercontent.com/asignua/filament-chat-pro-docs/main/art/chat-page.jpg)

A screenshot pasted straight from the clipboard waits as a chip until you send it:

![Pasting a screenshot](https://raw.githubusercontent.com/asignua/filament-chat-pro-docs/main/art/paste.jpg)

Pictures open in a lightbox; files download with one click:

![The lightbox](https://raw.githubusercontent.com/asignua/filament-chat-pro-docs/main/art/lightbox.jpg)

Search every message you have been part of, across conversations:

![Searching messages](https://raw.githubusercontent.com/asignua/filament-chat-pro-docs/main/art/search.jpg)

Dark mode:

![Dark mode](https://raw.githubusercontent.com/asignua/filament-chat-pro-docs/main/art/chat-page-dark.jpg)

## Purchase

Filament Chat Pro is a commercial plugin. Both tiers include one year of updates; after that the
plugin keeps working on the last release you received, and you can renew for further updates.

| Tier | Projects | Activations | Price | Renewal |
| --- | --- | --- | --- | --- |
| Single Project | 1 | up to 3 (production, staging, local) | €69 | €35 / year |
| Unlimited | any number, SaaS included | unlimited | €169 | €85 / year |

Refunds are available within 14 days of purchase.

**[Buy a licence on Anystack](https://checkout.anystack.sh/filament-chat-pro)** — after the purchase you receive a licence key and
access to the private Composer repository. See [LICENSE.md](https://github.com/asignua/filament-chat-pro-docs/blob/main/LICENSE.md) for the licence terms.

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5
- [`asignua/filament-chat`](https://github.com/asignua/filament-chat) `^1.21` (installed with it as a dependency)
- Real-time chat over Reverb or Pusher for the typing indicator (everything else works with polling)

## Installation

1. **Add the private repository** (the same for every customer):

   ```bash
   composer config repositories.filament-chat-pro composer https://filament-chat-pro.composer.sh
   ```

2. **Add your credentials.** The username is the e-mail address you bought the licence with; the
   password is your licence key. A **Single Project** licence is bound to a fingerprint, so the password
   is the key followed by a colon and the fingerprint you activated — usually the production domain:

   ```bash
   # Single Project
   composer config --auth http-basic.filament-chat-pro.composer.sh you@example.com "LICENCE-KEY:shop.example.com"

   # Unlimited
   composer config --auth http-basic.filament-chat-pro.composer.sh you@example.com "LICENCE-KEY"
   ```

   This writes `auth.json` next to your `composer.json` — keep it out of git (add `auth.json` to `.gitignore`).
   On CI and servers pass the same JSON through the `COMPOSER_AUTH` environment variable instead.
   A Single Project licence allows three activations (for example production, staging and local); manage
   them in your Anystack account.

3. **Require the package:**

   ```bash
   composer require asignua/filament-chat-pro
   ```

4. **Run the installer** — it publishes the config and the two migrations (a new `chat_attachments` table and `deleted_at` on the chat messages):

   ```bash
   php artisan filament-chat-pro:install --migrate
   ```

5. **Register both plugins** on your panel:

   ```php
   use Asignua\FilamentChat\FilamentChatPlugin;
   use Asignua\FilamentChatPro\ChatProPlugin;

   $panel
       ->plugin(FilamentChatPlugin::make())
       ->plugin(ChatProPlugin::make());
   ```

   That is all: Chat Pro mounts its own chat window instead of the stock one and switches the chat's message model to its own
   (the same table, plus soft deletes and attachments). Without `FilamentChatPlugin` on the same panel the panel refuses to boot
   with a message saying so.

   **Several panels:** register both plugins on **every** panel that has the chat — see [Several panels](#several-panels).

   If your project **published** the free chat's `pages/chat.blade.php` or `chat-window` view: the published page keeps mounting the stock
   window (it ignores `ui.window_component`) and a published `chat-window` view has none of the hook places — re-publish or merge them, or
   Chat Pro's features will not appear.

   If the project commits published assets (`public/css`), run `php artisan filament:assets` after installing and after upgrades.

## Quick start

```php
$panel
    ->plugin(FilamentChatPlugin::make()->users(fn (Builder $query) => $query->where('is_active', true)))
    ->plugin(
        ChatProPlugin::make()
            ->attachmentDisk('s3', 'chat')            // a PRIVATE disk; default: "local"
            ->attachmentLimits(maxFileSizeKb: 20480, maxFiles: 10)
            ->deleting(window: 15)                     // authors may delete for 15 minutes
            ->canDeleteUsing(fn (User $user, Message $message): bool => $user->isModerator())
    );
```

Every setter writes the matching key of `config/filament-chat-pro.php` (publish it with the installer); what the plugin does not set
comes from the config. Closures (`canDeleteUsing`, `canWriteInRecordConversationsUsing`, `hideReadReceiptsUsing`,
`alsoNotifyInRecordConversationsUsing`) and
`withoutRecordConversations()` live on the plugin only, so the config stays cacheable.

| Feature | Config | Plugin |
|---|---|---|
| attachments | `attachments.enabled` | `->attachments(false)` |
| pasting from the clipboard | `attachments.paste` | `->paste(false)` |
| disk / folder | `attachments.disk` / `.directory` | `->attachmentDisk('s3', 'chat')` |
| limits | `attachments.max_file_size` (KB) / `.max_files` | `->attachmentLimits(10240, 10)` |
| allowed files | `attachments.mimes` / `.extensions` | `->allowedFiles($mimes, $extensions)` |
| deleting, time window (minutes), keep the text | `delete.enabled` / `delete.window` / `delete.keep_text` | `->deleting(true, 15, keepText: false)` |
| who else may delete | — | `->canDeleteUsing(fn ($user, $message) => …)` |
| typing indicator | `typing.enabled` / `.throttle` / `.expire` | `->typing(false)` |
| search | `search.enabled` / `.min_length` / `.limit` | `->search(false)` |
| conversations of several panels | `panels.scope` (`shared` / `panel`) | `->panelScope('panel')` |
| record conversation after losing access to the record | `record_conversations.lost_access` (`hide` / `read_only`) | `->lostAccess('read_only')` |
| «Discuss in chat» opens the record conversation | `record_conversations.replace_discuss_action` | `->replaceDiscussAction(false)` |
| who of those who may see a record may write in its discussion | — | `->canWriteInRecordConversationsUsing(fn ($record, $user) => …)` |
| who of a conversation's members may write in it (announcements) | — | `->canWriteInConversationsUsing(fn ($user, $conversation): bool => …)` |
| record types referenced in this panel without their discussion (per panel) | — | `->withoutRecordConversations([EventResource::class])` |
| whose read status is hidden from whom | — | `->hideReadReceiptsUsing(fn ($reader, $viewer, $conversation) => …)` |
| who else is rung about a record conversation's message | — | `->alsoNotifyInRecordConversationsUsing(fn ($record, $message, $participants) => …)` |
| send limits (per minute, per hour) | `limits.per_person` / `.per_conversation` / `.per_person_per_hour` / `.per_conversation_per_hour` | `->sendLimits(perPerson: 20, perPersonPerHour: fn ($user) => …)` |
| delete conversations with no message for N days | `retention.days` / `retention.schedule` | `->retention(days: 730)` |
| support inbox for a team (record conversations) | `inbox.enabled` | `->inbox(fn ($user): bool => …, scope: fn ($query, $agent) => …, exclude: fn ($conversation): bool => …)` |
| «remind me» in the header | `reminders.enabled` / `reminders.schedule` | `->reminders(canRemind: fn ($user, $conversation): bool => …)` |
| saved replies in the composer | — | `->savedReplies(fn ($user, $conversation): array => ['Label' => 'Text'])` |
| pinned messages | `pins.enabled` | `->pins(canPin: fn ($user, $conversation): bool => …)` |
| polls in group and record conversations | `polls.enabled` | `->polls(canCreate: fn ($user, $conversation): bool => …)` |
| email digest, scheduled by the package | `digest.enabled` / `digest.schedule` | `->digest(schedule: false)` |
| download route | `routes.prefix` / `routes.middleware` | — |
| attachments table | `tables.attachments` | — (set it before migrating) |

## Features

### Attachments

- A **paperclip** next to the send button, **drag & drop** of files onto the conversation (a dragged link to a record still
  attaches the record — the free chat's feature is untouched), several files at once, an **upload progress** bar, and **preview chips**
  above the input where a file can be removed before sending.
- A message may be **only files** — the text can stay empty.
- In the feed pictures are **thumbnails** (one large, several in a grid) that open a **lightbox** (Esc closes, the arrow keys browse,
  a download link); everything else is a **card** with an icon, the name and the size.
- Checks happen when the file is picked, so a refused file disappears at once with a notification — and again when the message is
  sent, so nothing slips in through a race: **size** (`max_file_size`, KB), **count** per message, and an **allow-list**. A file must
  pass both lists: `extensions` (the name) and `mimes` (the content type **sniffed from the file itself**, never the browser's claim;
  `image/*`-style wildcards work). The defaults allow pictures, PDF, Office and OpenDocument files, zip, txt and csv; `null` for a list
  means "anything". SVG and HTML are not on the defaults.
- Files are written to a **private disk** (`attachments.disk`, default `local`), under `directory/Y/m/<ulid>.<ext>` — the client's
  file name only lives in the database and is cleaned (no paths, no control characters, 150 characters at most).

The width and height of a picture are stored, so the feed reserves its space before it loads.

#### Extending the attachment view

Add-ons (for example [Image Annotations Pro](https://github.com/asignua/filament-image-annotations-pro), which adds an «Annotate» button)
put markup into two places, through Chat Pro's own registry — it needs no newer free chat:

```php
use Asignua\FilamentChatPro\Enums\AttachmentHook;
use Asignua\FilamentChatPro\Support\AttachmentHooks;

$hooks = app(AttachmentHooks::class);

// In the lightbox caption, next to «Download». Once per message. The markup lives in the lightbox's Alpine scope:
// `items[index]` is {url, download, name, ulid}; `open = false` closes it. Context: message, mine.
$hooks->register(AttachmentHook::LIGHTBOX_ACTIONS, fn (array $context) => view('my.lightbox-button', $context));

// Inside the thumbnail of one picture (the button is position: relative, so a corner badge fits). Context: attachment, message.
$hooks->register(AttachmentHook::THUMBNAIL_AFTER, fn (array $context) => '<span>…</span>');
```

A string result is trusted HTML. Nothing is rendered while nothing is registered. The event `Events\AttachmentDeleted` is fired for
every attachment removed together with its message, so an add-on can delete what it hung on it.

### Clipboard paste

Press Ctrl/Cmd+V in the composer with a screenshot (or files copied in the file manager) on the clipboard: the files join the
pending uploads. A pasted picture has no real name — browsers call it `image.png` — so it is named `screenshot-YYYYMMDD-HHMMSS.png`
(the server applies the same rule as a safety net). **Default is prevented only when files were taken**: pasting text works exactly as
before, and a paste that carries text plus only an unnamed picture of it (a cell copied from a spreadsheet, a web page) pastes the text; files with real names, or a screenshot with no text, are attached.

### Deleting your own messages

A trash button in the message menu opens a confirmation (Filament's modal). The message is **soft-deleted**: everyone sees «Message
deleted» in its place (a quote of it too, and the unread counters follow), and the message is **really erased**: in the same transaction its
text, record reference and mentions are blanked in the row, its files and rows are removed, and the bell notifications that quoted it are
deleted — found by the message ulid they carry (free chat 1.18), whoever received them; older bells without it are matched by identity, never by time: chat notification type, member, this conversation's link, the author named in the title as the recipient's panel names them in the recipient's language, and the exact quoted preview. The other members' feeds refresh
through the chat's own channel. Hosts that need an audit trail set `delete.keep_text` (`->deleting(keepText: true)`): the row then keeps its
content — readable by anyone with database access. In the conversation list a deleted latest message gives way to the previous one (for groups
you left too).

- Who: the author, while still a member of the conversation, inside `delete.window` minutes (`null` — any time).
- Moderators: `->canDeleteUsing(fn ($user, $message): bool => …)`. It is asked for every message the menu shows, so keep it cheap;
  a closure "yes" still needs the person to be able to read the conversation.
- `Gate::allows('delete', $message)` follows the same rule, for your own code.
- Your own Gate can always say no, to the author and to moderators alike: a `Gate::before()` callback (or a policy of your own for
  the message model) that answers `delete` on a message with `false` hides «Delete» and makes `delete()` throw — for messages that
  must stay on record. A `true` grants nothing, so a blanket `Gate::before(fn ($user) => $user->isAdmin() ?: null)` does not let
  admins delete everyone's messages; use `canDeleteUsing()` for that.

  ```php
  // Your own rule decides which messages stay on record — here: every message in a record conversation.
  // It is asked for every message the menu shows, like canDeleteUsing(): keep it cheap.
  Gate::before(fn ($user, string $ability, array $args) => $ability === 'delete' && ($args[0] ?? null) instanceof Message
      && $args[0]->conversation->isRecord() ? false : null);
  ```
- Every deletion fires `Events\MessageDeleted` after the commit: `$message` (soft-deleted), `$deleter`, `$byAuthor` (false — a
  moderator) and `$body`, the text before it was erased. With the free chat's `MessageEdited` (`$editor`, `$previousBody`)
  that is every moderation action, for your audit log.
- Editing stays the free chat's rule.

### Send limits

`limits.per_person` and `limits.per_conversation` (`->sendLimits(perPerson: 20, perConversation: 60)`) cap the messages the
window accepts per minute — from one person across all conversations, and into one conversation from everyone;
`limits.per_person_per_hour` and `limits.per_conversation_per_hour` (`perPersonPerHour:`, `perConversationPerHour:`) do the same
per hour, on top. A person's two limits may also be decided per person, with a closure asked for each message:

```php
->sendLimits(perPerson: 20, perPersonPerHour: fn (User $user): ?int => $user->isOrganisation() ? 20 : null)
```

Past a limit the composer keeps the text and says when to try again (in seconds, or in minutes for a longer wait). All are off
(null) by default. Messages you send from code
(`ChatService::send()`) are not counted, so a system account is never held back. The counters live in Laravel's rate limiter
(the cache).

To warn before the refusal, `SendLimits::remaining($user, $conversation)` gives each limit that is set — the limit, the
messages left and the seconds until its window resets (0 when nothing is counted yet):

```php
use Asignua\FilamentChatPro\Support\SendLimits;

SendLimits::remaining($user, $conversation);
// ['per_person_per_hour' => ['limit' => 20, 'remaining' => 3, 'resets_in' => 1260]]
```

### Typing indicator

While someone types, the others see «Olga is typing…», «Olga and Ivan are typing…» or «3 people are typing…» above the input; it
disappears after `typing.expire` seconds (6) without a new signal or when a message arrives. The signal is a client **whisper** over
the private channel `filament-chat.conversation.{conversationUlid}`, at most one per `typing.throttle` seconds (3), authorised for the
conversation's **current** members only — and, since 1.8, only while they also fit the conversation's panel (among its people,
`canAccessPanel()`) and may `view` the conversation; in a record conversation for whoever may write in it, member or not (a
read-only participant may not). A record conversation's reader typing before their first message is named too. The whisper carries just a member key and the names come from the server-rendered page, so a
whisper cannot inject text. It is **not authenticated beyond membership**: Pusher/Reverb client events do not carry a verified sender, so
any member can whisper on behalf of another member's key — fine for a «typing» hint, never a basis for any decision. It leaves the channel
when you switch conversation.

**Real-time only.** It needs the chat running over Reverb/Pusher (`FILAMENT_CHAT_REALTIME=true`). With polling the feature renders
nothing — there is no channel to whisper on.

### Message search

- A box above the conversation list searches **all your conversations**: hits show the conversation, the author, the date and a
  snippet with the match highlighted; a click opens the conversation and jumps to the message.
- A magnifier in the conversation header opens a bar at the top of the feed that searches **this** conversation only.
- The query runs only when the term changes; the hits are kept as ids and re-read (with the membership check) on every render, so polls
  and re-renders never search again. A plain case-insensitive `LOWER(body) LIKE` on the text (`%`, `_` in what you type are literal);
  SQLite's `LOWER` only folds ASCII, so on SQLite non-Latin text is matched case-sensitively (MySQL, MariaDB and PostgreSQL are fine), at least `search.min_length` characters (2),
  at most `search.limit` hits (30), newest first. Deleted messages are skipped; in a group you left you find only what was written
  before you left. Search covers the conversations you take part in: a record conversation gives hits only if you have taken
  part in it and only while you may read it (its hits name the record) — a reader who never wrote opens it from the record page, search does not
  find it for them. With `panels.scope = panel`, searching inside a chat panel covers that panel's conversations and those without
  a panel (from before). A system message (free chat `sendSystem()`) is also found in the languages listed in the free chat's
  `messages.system_locales` (free chat 1.18) — its hit shows the text in the reader's language. Queries live in `MessageSearchRepository`. For millions of messages bring your own engine.

### Multi-tenancy

With [multi-tenancy](https://github.com/asignua/filament-chat#multi-tenancy) turned on in the free chat (`$panel->tenant(...)`, or `->resolveTenantUsing()`), Chat Pro stays inside the tenant too:

- **Search** finds messages of the current tenant's conversations only — the same two people in two tenants never see each other's text across the line (a hit list kept from another tenant cannot be re-read either).
- **Attachments**: a file is served only to someone who still belongs to the conversation's tenant.
- **Typing**: the channel name carries the tenant (`filament-chat.tenant.{tenant}.conversation.{ulid}`) and is authorised against it.

Nothing to configure; needs `asignua/filament-chat` ^1.8 and its `add_tenant_to_filament_chat_conversations` migration. Without a tenant (console, queue) nothing is narrowed.

### New-message sound

- A short chime when a message from someone else arrives — on any page of the panel and in a background tab (the free chat's
  `filament-chat-incoming` browser event). Silent when that conversation is on the screen of a visible tab; one tab of the
  browser plays it.
- The built-in chime is Web Audio (no file); `sound.url` (or `->sound(url: '/sounds/ding.mp3')`) plays your file instead. Browsers
  let a page sound only after the first click or key press on it.
- Everyone can turn it off with the speaker button in the conversation header — remembered in that browser. A conversation muted with chat's 🔕 (chat 1.11) never sounds, nor one that does not notify you (a record conversation you only read, `read_only`). `sound.enabled` / `->sound(false)`.

### Desktop notifications

- A browser notification (the system's own, outside the page) when a message from someone else arrives: the sender, the
  conversation for a group, and the start of the message. A click brings the tab forward and opens the conversation — in the
  slide-over, or on the Chat page.
- Each person turns them on with the «Enable notifications» bell in the conversation header: the browser asks for the
  permission once, and the same button turns them off and on again — remembered in that browser. Blocked in the browser's
  settings, the button says so.
- The rules of the sound: nothing for a conversation muted with 🔕, nor one that does not notify the person (a record
  conversation they only read, `read_only`); one tab of the browser shows it; one notification per conversation, the next
  message replaces it. None while a tab of the panel is in front of them (visible and focused) — the toast is there.
- The event carries no text: the tab asks the server, which checks the conversation as for the toast (they see it, did not mute
  it, may be notified, did not write it, had not left the group).
- The page must be served over HTTPS (or localhost). They show while the browser is open, on any of its tabs of the panel; with
  the browser closed nothing arrives (that would be Web Push). `desktop_notifications.enabled` / `->desktopNotifications(false)`.

### Web Push

Desktop notifications show while the browser is open. Web Push reaches people with it closed, and on a phone: the browser's
push service wakes a service worker, which shows the notification.

```php
$panel->plugin(ChatProPlugin::make()->webPush());
```

1. `php artisan chat-pro:vapid` prints three lines; add them to `.env` (it never writes the file). The subject must be a `mailto:`
   address or an `https://` URL (Apple refuses any other; the console warns). New keys later are fine: each browser subscribes
   again with them on its next visit to the panel, and the rows of the old keys are deleted when the push service refuses them.

   ```
   CHAT_PRO_VAPID_PUBLIC=…
   CHAT_PRO_VAPID_PRIVATE=…
   CHAT_PRO_VAPID_SUBJECT=mailto:you@example.com
   ```

2. Publish and run the migration (`php artisan filament-chat-pro:install --migrate`; it adds `chat_push_subscriptions`).
3. Run a queue worker: pushes are queued (`QUEUE_CONNECTION=sync` works, but sends inside the request).
4. Serve the panel over HTTPS. `minishlink/web-push` is installed with the package.

- **Who gets one.** The people the bell rings: the first unread message of a conversation, and every mention, even in a muted
  conversation. It does not depend on database notifications. `sendSystem(notify:)` closures are honoured (and are now asked when
  bells are off but push is on). The text is plain, in the recipient's locale, and a click opens the conversation in its panel.
- **Turning it on.** The same «Enable notifications» bell in the conversation header; one subscription per browser serves all
  panels. Logging out stops pushes to that browser. While a tab of the chat is in front of them no push is shown (except on Safari and iPhone and iPad, which always show it).
- **Every chat panel is a small web app of its own.** Each serves its own service worker and manifest under its own path
  (`/{panel}/chat-push/sw.js`, `manifest.webmanifest`); nothing is registered at `/`, and a panel at the root path gets no Web Push.
  A panel with domains gets routes per domain.
- **Name and icons** of the installed app: `->webPush(name: 'Boucle · Équipe', icons: [['src' => '/img/icon-512.png', 'sizes' => '512x512']])`.
  Both take a value or a `fn (Panel $panel)` closure; the defaults are the panel's brand name and favicon. `manifest: false` serves no manifest.
  Settings are installation-wide, like every Pro setting.
- **iPhone and iPad** need iOS 16.4+ and the site added with «Add to Home Screen» first; the button shows a hint otherwise. Each
  home-screen app is separate there: someone who adds two panels as two home-screen apps subscribes in each and gets each
  notification once per app.

`web_push.enabled` / `->webPush(false)`.

#### Panels as installed apps

Each panel's worker and manifest are the base for installing the panel as an app on a phone or a desktop. These are all
opt-in, need Web Push on, and are installation-wide:

- **Manifest members.** `->webPush(shortName: 'Équipe', themeColor: '#0f766e', backgroundColor: '#ffffff', lang: 'fr')`, each
  a value or a `fn (Panel $panel)` closure (config `web_push.short_name`, `theme_color`, `background_color`, `lang`).
  `short_name` is the label under the home-screen icon and defaults to the name; the others are left out unless set. The
  theme color also goes into the page's `<meta name="theme-color">`.
- **Offline page.** `->offlinePage('boucle.offline')` (a view name, or `fn (Panel $panel)` returning a view, an `Htmlable` or
  HTML; config `web_push.offline_view`). Each panel serves it at `/{panel}/chat-push/offline`; the worker caches it when it
  installs and shows it when a navigation inside the panel fails for lack of network. Nothing else is cached, and Livewire
  requests, assets and API calls are never touched, so the page has to carry its own styles and images (inline or `data:`
  URLs). A changed page changes the worker, and the browser picks it up on its next check, so keep the page the same on
  every request (no `@csrf`, timestamps or per-user text). A view that fails to render is reported and left out, and the
  push goes on. With an offline page every page of the panel registers its worker, whether or not the browser subscribed
  to pushes.
- **Icon badge.** `->appBadgeUsing(fn (Model $user, Panel $panel): int => …)` gives the count shown on the installed app's
  icon (the Badging API). It is set on every page load and with every push, the chat's and your own, and cleared at zero.
  `$panel` is the panel whose app shows it: a push carries the count of the panel whose worker holds that browser's
  subscription. A closure that throws is reported, and the push still goes out without a badge. On iPhone and iPad the badge
  needs the Home Screen app and the notification permission.
- **Your own pushes.** Work news that is not a chat message goes through the same sender and subscriptions:

  ```php
  use Asignua\FilamentChatPro\Services\AppPushService;

  app(AppPushService::class)->send($user, panel: 'espace', title: 'New assignment', body: 'Rue de la Paix, 2 pm',
      url: '/espace/assignments/12', tag: 'assignment-12');
  ```

  It is queued and reaches every browser and installed app where the person turned notifications on. A browser switched
  Off gets nothing. `panel` gives the icon, plus the URL when none is given (the panel's home). A newer push with the same
  `tag` replaces the older one. Unlike chat pushes it is always shown, even with a tab of the panel in front. The method
  returns `false` when Web Push is off and throws for an empty title, a URL over 1024 bytes, a tag over 128 bytes or a panel
  without Web Push. A URL outside the chat panels opens in a new window. There is no access check:
  your code decides who gets it.

### Email digest

- Messages from others left unread for `digest.after` minutes (60) go to the person's email: one mail with every such
  conversation — its title, how many wait, the latest `digest.messages_per_conversation` (3) messages and a link. Never twice about
  the same messages (`conversation_participants.digest_message_id`); new messages later make a new mail.
- `filament-chat-pro:send-digests` is scheduled by the package every `digest.every` minutes (5) — the host needs the scheduler, and
  a queue worker (the mail is queued). To schedule it yourself (around deploys, quiet hours), set `digest.schedule` to false
  (`->digest(schedule: false)`) and run the command at any cadence you like: each run mails only what is due, never twice.
- Recipients: people still in the conversation, with an address (`routeNotificationForMail()` or `email`), who have not muted the
  conversation (chat 1.11) and who may use it **in its panel**: among that panel's people (its `FilamentChatPlugin::users()`), allowed
  into it (`canAccessPanel()`) and allowed to `view` the conversation — your `Gate::before()` / `after()` callbacks are honoured. In a
  record conversation only those it rings (a read-only participant gets no mail). The links open the panel the recipient may chat in.
  `digest.preview` false keeps the message text out of the mail; `digest.timezone`
  — the zone of the times shown (`app.timezone` by default). Without the migration there is no digest.
- A person refused at a run has those messages marked as seen for the digest: one who regains access later is not mailed about the
  period they were refused (they find the messages in the chat).
- Bots: `->agentMessagesInDigest(false)` (`digest.agent_messages`) leaves messages from [agent authors](#agent-authors-messages-from-a-bot-with-no-user-account)
  out of the digest. They are neither mailed nor counted, so a conversation where only a bot wrote («Got it, we're looking
  into it») sends no mail. A person's message there still does, listed without the bot's lines. Unread counters in the chat
  do not change; for those, see `->agentMessagesCountAsUnread(false)` under [agent authors](#agent-authors-messages-from-a-bot-with-no-user-account).

### Retention and personal data

- **Retention:** `retention.days` (`->retention(days: 730)`) deletes conversations with no message for that many days (one
  never written in counts from its creation) for good — messages, reactions, files, participants and the bells that link to
  them (new message, mention, reminder). Off (null) by default. The package schedules `filament-chat-pro:prune-conversations` daily at 03:30; `retention.schedule`
  false (`->retention(730, schedule: false)`) leaves it to you. `--dry-run` lists what would go, `--days=` overrides the period.
  Every tenant and panel is pruned. Each deletion fires `Events\ConversationDeleted` (`$conversation`, `$reason`).
- **Conversations that are never pruned:** `->retention(days: 731, keep: fn (Builder $query) => $query->where('subject_key', 'like', 'team:%'))`
  — the closure narrows a query of all conversations to the ones to keep (permanent groups, announcements); they are left out
  by key, so conversations where the column is NULL (direct ones have no `subject_key`) are still pruned.
- **Export for a right of access request:** `php artisan filament-chat-pro:export-messages {user key} --path=export.json`, or
  `app(MessageExport::class)->forUser($user)` for an array. It holds the conversations the person is or was in (type, group
  title, record, joined / left / last read / muted), every message they wrote (text as stored, record reference, mentions,
  sent / edited / deleted times, the names, types and sizes of their files — not the files) and their reactions. Messages of
  other people are not included.

### Support inbox, reminders and saved replies

For a team that answers record conversations — moderators, support, volunteers answering the organisations that write about
their records. Needs the `create_filament_chat_pro_inbox_tables` migration (see [Upgrading notes](#upgrading-notes)).

```php
ChatProPlugin::make()
    ->inbox(fn (User $user): bool => $user->isModerator(),
        scope: fn (Builder $conversations, User $agent) => $conversations->whereIn('subject_id', $agent->cityEventIds()),  // optional
        exclude: fn (Conversation $conversation): bool => $conversation->subject?->isClosed() ?? false)                  // optional
    ->reminders(canRemind: fn (User $user, Conversation $conversation): bool => $user->isModerator())                   // optional rule
    ->savedReplies(fn (User $user, Conversation $conversation): array => $user->isModerator() ? [
        'Thanks' => 'Thanks for your message — we are looking into it.',
        'Rules' => 'Please read our publishing rules: https://…',
    ] : [])
```

- **Waiting for a reply.** A message from someone outside the team marks its record conversation as waiting, from its first
  unanswered message; a message from the team answers it. A system message changes nothing. Messages sent from code count too.
  A conversation `exclude` says yes to never waits (a closed record). Deleting a message works the state out again from what is
  left — a deleted answer puts the question back in the queue (a merge of two records does the same, and a message whose author's
  account is gone counts as an answer); `InboxService::recompute($conversation)` does the same from code:
  call it when someone loses access to the record (whoever may no longer see the conversation does not keep it waiting) or when
  your `exclude` answer changes.
- **The team's list** gets filters above the conversations: *My conversations* (as before), *Waiting for a reply* (oldest first),
  *Claimed by me*, *Resolved*. They list the record conversations the team member **may see**, member or not (opening one
  does not join it; writing does, as always), narrowed by `scope` — e.g. to their city. Up to 200 per view; the search box
  narrows them by title.
- **Claim** (the hand in the header) tells the team someone is on it: the others see «Claimed by Olga». It does not lock the
  conversation. **Resolve** takes it off the waiting list until someone outside the team writes again, which reopens it.
- **Reminders** (`->reminders()`, anyone, any conversation they may see — `canRemind:` narrows it, e.g. to the team): the clock in the header — in an hour, tomorrow at
  9:00, next Monday at 9:00 (the panel's timezone — `FilamentTimezone`, as the chat shows its times; since 1.17). At that time the person gets a bell that opens the conversation; one reminder
  per person and conversation. `filament-chat-pro:send-reminders` is scheduled every minute; `->reminders(schedule: false)`
  leaves it to you.
- **Saved replies**: a button in the composer lists them; a click puts the text in the composer (after what is typed), to edit
  before sending. The closure is asked when the window renders, for the person and the open conversation.
- From code: `InboxService` (`claim()`, `unclaim()`, `resolve()`, `reopen()`, `recompute()`, `queue($agent, InboxService::AWAITING)`,
  `state($conversation)`) and `ReminderService` (`remind($conversation, $user, $at)`, `cancel()`, `canRemind()`, `sendDue()`).

### Pinned messages and polls

Both need the `create_filament_chat_pro_pins_and_polls_tables` migration.

- **Pins** (`->pins()`): a bookmark in the message menu pins a message; the conversation's pinned messages (up to 10) show in a
  bar above the feed — the newest, or all of them unfolded — and a click jumps to the message. Whoever may write in the
  conversation pins and unpins; `->pins(canPin: fn (User $user, Conversation $c): bool => $c->created_by_user_id === $user->id)`
  narrows it. A deleted message leaves the bar; pins follow merged record conversations.
- **Polls** (`->polls()`, group and record conversations): a chart button in the composer opens a form — the question, the
  options (one per line, 2 to 10), one answer or several. The poll is a message whose text is the question. Members vote with
  a click (a click on their vote takes it back; with several answers each option toggles), see the counts and how many people
  voted — not who. The author closes the poll. `->polls(canCreate: fn (User $user, Conversation $c): bool => $user->isModerator())`
  narrows who may open one; everyone who may write still votes. From code: `PollService::create($conversation, $author, $question, $options,
  multiple: true)`, `vote()`, `close()`, `results()`.

### Announcements: system messages with files and a link, read-only groups

A system message can read like a short card: a cover, a title and formatted text, a few buttons, its own width — or your own
Blade view for its key. None of it needs the chat's inner markup.

- **Files and a link with a system message** (`SystemMessageService`): the free chat's system message — a translation key shown
  in each reader's language — plus files stored like a person's attachments (pictures in the grid and the lightbox, the same
  download route and the same type and size rules; attachments must be on) and one link under the text. The link is an
  http(s) URL or a path of your app (anything else is refused); its label is a translation key read in the reader's language
  with the same parameters, or the URL itself. A file that is refused stores nothing and rings nobody. Deleting the message
  takes its files and its link with it.

  ```php
  app(SystemMessageService::class)->send(
      $announcements,
      'boucle.released',                       // lang/fr/boucle.php: 'released' => 'La version :version est sortie.'
      ['version' => '2.3'],
      files: [storage_path('app/changes/2.3.png')],   // paths on the server, or UploadedFile / Illuminate\Http\File
      link: route('changes.show', 42),
      linkLabel: 'boucle.see_changes',
  );
  ```
- **A cover, several links or buttons, alt text:** `cover:` puts a picture across the top of the message instead of the
  grid; `links:` adds more links, each a text link or a Filament button (after `link:`, which stays as it was);
  `SystemFile::make($path)->alt('boucle.screen_alt')` gives a picture its alternative text (a translation key read with the
  message's parameters, or plain text) instead of its file name — in the feed, in the lightbox and on the cover.

  ```php
  use Asignua\FilamentChatPro\Data\SystemFile;
  use Asignua\FilamentChatPro\Data\SystemLink;

  app(SystemMessageService::class)->send(
      $announcements,
      'chat.annonces.nouveaute',
      ['version' => '2.4'],
      cover: SystemFile::make(storage_path('app/changes/2.4.png'))->alt('chat.annonces.cover_alt'),
      links: [
          SystemLink::make(route('changes.show', 24), 'chat.annonces.see')->button(),
          SystemLink::make('/admin/changes', 'chat.annonces.all')->button(color: 'gray'),
      ],
  );
  ```
- **Markdown:** `->systemMarkdown('chat.annonces.*')` reads the text of those keys as Markdown — paragraphs, lists, emphasis,
  inline code, links, tables (GitHub's flavour). It is made safe: HTML in it is escaped, `javascript:` and `data:` links are
  dropped, a picture shows as its alt text (no request to another server), another site's link opens in a new tab. The
  parameters stay text: their Markdown characters are escaped, so an organiser's `*Pride*` stays as typed (use them outside
  inline code). Previews, toasts, bells and search get the text without its marks. No argument — every system message.
  A parameter that carries text you wrote yourself (an announcement's body) can be Markdown too: name it in `params:`.
  It is made as safe as the key's text; put it on a line of its own so its lists and headings read as such. When
  several calls match a key, the parameters of all of them count.

  ```php
  // lang/fr/chat.php: 'annonces' => ['nouveaute' => "### Boucle :version\n\n- Recherche plus rapide\n- Export en `CSV`"]
  ChatProPlugin::make()->systemMarkdown('chat.annonces.*')

  // 'annonces' => ['texte' => "### :titre\n\n:corps"] — :corps is Markdown, :titre stays text
  ChatProPlugin::make()->systemMarkdown('chat.annonces.texte', params: ['corps'])
  ```
- **The same Markdown outside the chat:** `SystemMarkdown` is the renderer the chat uses, so a page of your own (an
  updates page, a mail) draws the same text the same way. `SystemMarkdown::toHtml($markdown)` returns safe HTML as an
  `HtmlString`, `SystemMarkdown::toText($markdown)` the text without its marks on one line (what previews and bells
  show), and `SystemMarkdown::escape($text)` escapes a value's Markdown characters so it reads as typed.

  ```php
  use Asignua\FilamentChatPro\Support\SystemMarkdown;

  {{ SystemMarkdown::toHtml('### '.SystemMarkdown::escape($update->titre)."\n\n".$update->texte) }}
  ```
- **Width and alignment:** `->systemLayout($for, width: 'wide', align: 'start')` instead of the centred pill: `width`
  `'auto'` (the pill, up to 85 %), `'wide'` (a card up to 36 rem) or `'full'` (the feed's width), `align` `'center'`, `'start'`
  or `'end'`. A wide or full one reads at 14 px. `$for` is a key, a pattern with `*`, a list of them, or
  `fn (Message $message, Conversation $conversation): bool` to choose by conversation. The first match wins.

  ```php
  ChatProPlugin::make()
      ->systemLayout(fn (Message $m, Conversation $c): bool => $c->title === 'Annonces', width: 'full', align: 'start')
  ```
- **Your own view per key:** `->systemMessageView('chat.annonces.nouveaute', 'boucle.chat.nouveaute')` — your Blade view
  draws those messages instead of Chat Pro's notice. `$for` as above; call it again for more keys, the first match wins. The
  view goes inside the feed row, which keeps `data-fchat-system` and `data-fchat-system-key`, and gets:

  | Variable | |
  |---|---|
  | `$message`, `$conversation` | the message and the open conversation |
  | `$key`, `$params` | its translation key and parameters |
  | `$text` | the text in the reader's language, plain (escape it: `{{ $text }}`) |
  | `$html` | safe HTML: the Markdown if it is on for the key, else the escaped text with its line breaks (`{{ $html }}`) |
  | `$markdown` | whether `$html` is Markdown |
  | `$cover` | `['url', 'alt', 'width', 'height']` or null |
  | `$links` | a list of `['url', 'label', 'button', 'color', 'external']` |
  | `$attachments`, `$files` | the other files: the models, and Chat Pro's grid and cards already rendered |
  | `$after` | what `ChatHook::SYSTEM_MESSAGE_AFTER` hooks print — put it where you want it |
  | `$time`, `$layout` | the time; `['width', 'align']` from `systemLayout()` |

  ```blade
  {{-- resources/views/boucle/chat/nouveaute.blade.php --}}
  <article class="announcement">
      @if ($cover) <img src="{{ $cover['url'] }}" alt="{{ $cover['alt'] }}"> @endif
      <div class="announcement-body">{{ $html }}</div>
      {{ $after }}
      @foreach ($links as $link)
          <x-filament::button tag="a" :href="$link['url']" size="sm">{{ $link['label'] }}</x-filament::button>
      @endforeach
      {{ $files }}
      <time>{{ $time }}</time>
  </article>
  ```

  Chat Pro's own notice keeps a fixed order: cover, text, the `SYSTEM_MESSAGE_AFTER` hooks, links, files, time. Its hook no
  longer prints the links and files, so yours is the only one in that place.
- **One chime per burst:** several messages of one conversation that come within a few seconds of each other — 19 system
  messages sent at once — ring once, and keep one toast that counts them («19 new messages»).
- **Read-only for some members:** `->canWriteInConversationsUsing(fn (Model $user, Conversation $conversation): bool => …)`
  decides who of a conversation's members may write in it — your announcements group, where only system messages and a few
  authors post. Whoever gets `false` reads it and is notified, but gets no composer and cannot react, edit or vote in its
  polls; they may still leave or mute it. `ChatService::send()` refuses them too, so let an account you post with through.
  System messages are not asked; record conversations follow `canWriteInRecordConversationsUsing()` instead.
  Installation-wide; asked on every render, so keep it cheap.

  ```php
  ChatProPlugin::make()
      ->canWriteInConversationsUsing(fn (User $user, Conversation $c): bool => $c->title !== 'Announcements' || $user->is_staff)
  ```

### Agent authors: messages from a bot, with no user account

Code can write into a conversation under an **agent identity**: a key, a name and an avatar, and no account behind it. It is
for a triage bot, an assistant or an integration that answers in the chat. (An «agent» in the support inbox below is a
team member who answers; an agent author is a bot. They are different things.)

```php
use Asignua\FilamentChatPro\Data\ChatAgent;
use Asignua\FilamentChatPro\Services\AgentMessageService;

app(AgentMessageService::class)->send(
    $conversation,
    ChatAgent::make('triage')->name('Triage agent')->avatar('https://cdn.example.com/bots/triage.png'),
    'Looking into it. @Anna can you check the invoice?',
    replyTo: $message->ulid,                // optional: a reply to a message of this conversation
);
```

- **`ChatAgent`:** `make($key)` with a key of lowercase letters, digits, `_`, `.` and `-` (up to 64, starting with a letter or
  digit), `->name()` (1 to 255 characters) and `->avatar()` (an `http(s)://` URL or a path of your app starting with a single
  `/`; empty means initials). Anything else throws `InvalidArgumentException`. The key is the identity: one key is one author,
  and it never merges with a person, whatever the key looks like.
- **Names and avatars, `->agentUsing()`:** every message stores a snapshot of the key, name and avatar, so history stays
  readable when the bot is gone. Add `->agentUsing(fn (string $key): ?ChatAgent => …)` to the plugin and the profile you
  return wins over the snapshot, so a renamed bot or a new picture shows in old messages too. Return `null` and the snapshot
  is used. The resolver cannot change the key, and it is asked once per key per request or queued job, so a rename reaches
  a long-lived worker without a restart. Keys and profiles are installation-wide: the resolver gets only the key, no
  conversation or tenant.

  ```php
  ChatProPlugin::make()
      ->agentUsing(fn (string $key): ?ChatAgent => Bot::query()->where('key', $key)->first()?->toChatAgent())
  ```
- **A normal bubble:** the same text, links and `@mentions` as a person's message; a person can reply to it.
  Mentions ring like normal mentions (even in a muted conversation) and reach only the **members** of the
  conversation: nobody is joined, and the bot is not a member, has no unread state and cannot be mentioned.
- **Direct conversations:** a person's message shows no name or avatar there, but an agent's always does.
- **In the support inbox:** an agent message is a team reply. It clears «waiting for a reply», and keeps a resolved
  conversation resolved. The same goes for recomputing the state after a deletion. If your bots only acknowledge
  («Got it, we're looking into it») and a person should still answer, add `->agentRepliesClearWaiting(false)`: agent
  messages then leave the inbox state alone (they neither answer, nor make a conversation wait, nor reopen a resolved
  one), in `recompute()` as well.
- **Named everywhere:** search hits, the email digest, the deletion notice, bells, desktop notifications and Web Push show
  the agent's name (escaped) instead of «Unknown user». To keep bots out of the digest altogether, use
  `->agentMessagesInDigest(false)` (see [Email digest](#email-digest)).
- **Unread counters and bells, `->agentMessagesCountAsUnread(false)`:** by default an agent message is unread for every
  member and rings like a person's. With `false` (config `agent_messages.count_as_unread`) agent messages are left out of
  every unread counter and badge (navigation, top bar, list, tab title, the record action), start no «new messages» line
  and ring nobody about a new message: no bell, toast, sound, desktop notification or Web Push. A mention by an agent
  still rings the person mentioned. A person's message after a bot's is the first unread one and rings as usual. The
  digest has its own switch (above).
- **Bots that never ring, `->agentMentionsRing(false)`:** an agent's «@Name» then rings nobody as a mention (config
  `agent_messages.mentions_ring`): no mention bell, toast, sound, desktop notification or Web Push, and it no longer
  breaks a mute. The name stays highlighted in the text. Together with `->agentMessagesCountAsUnread(false)`, agents ring
  nobody at all. Alone, the person mentioned is rung as about any other message (the first unread one, not in a muted
  conversation). Mentions by people are unchanged.
- **Rights:** nobody edits an agent message; moderators who may delete (`->deleting()`) can delete it. Send limits
  (`->sendLimits()`), `canWriteInConversationsUsing()` and read-only groups do not apply: the code is trusted. The
  conversation has to belong to the current tenant.
- **Mentions, replies and records:** mentions and replies follow the chat's `mentions` / `replies` switches, and
  `referenceType` / `referenceId` attach a record reference.
- **Migration:** needs `asignua/filament-chat` ^1.23.0 and its `add_agent_to_filament_chat_messages` migration
  (`composer update`, `php artisan filament-chat:install`, then `php artisan migrate`). Only agent messages need it, nothing
  else changes without it; before it runs, `send()` throws a `LogicException` that says so.

### Hidden read receipts

The free chat shows ✓ sent and ✓✓ read on your own messages. `->hideReadReceiptsUsing()` hides some readers' read status from
some people — volunteers who would rather not show "read" to the organisations they answer:

```php
ChatProPlugin::make()
    ->hideReadReceiptsUsing(fn (User $reader, User $viewer, Conversation $conversation): bool => $reader->is_volunteer && !$viewer->is_volunteer)
```

`true` keeps `$viewer` from seeing that `$reader` read their messages: no ✓✓, no name in the "not read by" hint, no live update of
the ticks. A hidden reader is not counted: in a group the others decide "read by all", in a direct conversation the message stays
"sent". It applies to every conversation type and is asked per reader on every render, so keep it cheap (no queries).
Installation-wide; presence has its own rule in the free chat (`hidePresenceUsing()`).

### Several panels

The free chat runs on one panel; with Chat Pro every panel can have it — an `/admin` for staff and a `/volunteer` for volunteers,
each with its own people, references, colour, slug and tenancy, set on its own `FilamentChatPlugin`:

```php
// AdminPanelProvider
$panel
    ->plugin(FilamentChatPlugin::make()->users(fn (Builder $query) => $query->where('is_staff', true)))
    ->plugin(ChatProPlugin::make());

// VolunteerPanelProvider
$panel
    ->plugin(FilamentChatPlugin::make()->users(fn (Builder $query) => $query->where('is_volunteer', true))->slug('talk'))
    ->plugin(ChatProPlugin::make());
```

- **Register `ChatProPlugin` on every chat panel.** Chat Pro swaps the chat window and the message model for the whole app, so a
  panel with the chat but without Chat Pro would get half of it. A request to any Chat Pro panel — and to the mis-set panel
  itself — then throws a `RuntimeException` naming the panel; in the console (`migrate`, `queue:work`, `package:discover`,
  deploys) the same problem is only logged as a warning, so deploys keep working. A panel without the chat is not concerned.
- **Pro settings are installation-wide** (`config/filament-chat-pro.php`, the `ChatProPlugin` setters): attachments, typing,
  search, sound, desktop notifications, Web Push, digest, the panel scope and the record-conversation settings are the same on every panel. When two panels
  set the same setting, the panel registered last wins; `canDeleteUsing()` too — the last panel that sets it wins, and a panel that
  does not set it keeps what an earlier one set. Set them once, or identically on each panel.
- **Closing the chat for a request** (free chat 1.19, `FilamentChatPlugin::make()->closedUsing(fn (): bool => …)` on the panel):
  besides the free chat's page, dock and components, file downloads and the typing channel refuse, and the record page's
  discussion action and the sound player are not rendered. A download and the typing channel are outside any panel: there the
  chat counts as closed when any chat panel's closure says so, whichever panel the conversation belongs to (since 1.16.1) — so
  setting the closure on the panel the admin acts in is enough.
- **Deleting is per panel** (since 1.13): `->deleting(false)` on one panel and `->deleting(window: 15)` on another each hold in
  their own panel. A panel that does not call `deleting()` follows the config, which the last panel that called it also wrote (as
  before); code that deletes outside any panel follows the config too. `keepText` stays installation-wide.
- **Bells, mentions and the digest are built as their recipient sees the conversation:** in the recipient's panel, so its
  `userName()` names the author, with `titleFor()` titles, in the recipient's `HasLocalePreference` language. Deleting a message
  finds its bells by the message ulid they carry (free chat 1.18); an older bell, the same way it was built.
- **Which conversations a panel sees: `panels.scope`** (`->panelScope()`):
  - `shared` (default) — every chat panel sees every conversation, as with one panel; a person in two panels has the same
    conversations in both. The panels must then separate conversations **the same way**: the same tenancy setup (no tenancy on any,
    or the same Filament tenant model on all, or a tenant resolver on all — two custom `->resolveTenantUsing()` resolvers count as
    the same setup, so make sure they return the same tenants). A mismatch throws at request time (logged in the console), with a
    message naming the two panels; make them equal or use the `panel` scope.
  - `panel` — each panel sees the conversations started in it, and those from before (no panel stamped) in every panel. Needs the
    free chat's optional `add_panel_to_filament_chat_conversations` migration (nullable `panel_id`); until it runs every panel sees
    every conversation (a warning is logged in the console). Switching from `shared` to `panel` keeps what exists: the same two
    people keep their direct conversation and a record keeps its discussion in every panel (no second one is started per panel;
    where both exist, the one from before wins). To hand existing conversations to a panel:
    `UPDATE chat_conversations SET panel_id = 'admin' WHERE panel_id IS NULL` — the other panels then start their own conversation
    for the same pair or record.
- **Which panel a link opens** (bells, the digest, the record page link): the current panel when the person may chat in it and can
  access it; otherwise the first panel of the free chat's `panels.home` they fit (`config/filament-chat.php`:
  `'panels' => ['home' => ['admin', 'volunteer']]`; unlisted panels follow in registration order). In the `panel` scope a conversation
  stamped with a panel always opens there. The digest, which runs with no current panel, links into the recipient's panel.
- **Downloads, typing, the digest and search are judged in the conversation's panel**: the person must be among that panel's people,
  allowed into it (`canAccessPanel()`) and allowed to `view` the conversation there; the panel's guard is used (a panel on
  `->authGuard('volunteer')` works). In the `shared` scope that is the panel the conversation opens in for that person (see the
  links above); in the `panel` scope the conversation's own panel. With the `panel` scope search inside a chat panel covers that
  panel's conversations and those without a panel.

A host with one chat panel needs nothing of this.

### Record conversations

Every record of a [referenceable type](https://github.com/asignua/filament-chat#record-references) gets a **discussion**: one
conversation per record (and tenant, and panel in the `panel` scope), open to everyone who may see the record — no group to keep up
to date. Needs the free chat's `add_subject_to_filament_chat_conversations` migration: record conversations start working once it has
run. Until then `RecordConversationAction` is hidden and «Discuss in chat» stays the free action (its form), whatever the switch says.
On PostgreSQL mind that `subject_id` is a string column: a relation of your own from a record to its discussion
(`morphOne(Conversation::class, 'subject')`, `whereHasMorph()`) compares it with an integer or UUID key and needs a cast there; the
package itself never queries that way.

Put the button on the record page:

```php
use Asignua\FilamentChatPro\Actions\RecordConversationAction;

protected function getHeaderActions(): array
{
    return [RecordConversationAction::make()];
}
```

«Discussion» opens the record's conversation in the dock (on the Chat page when the dock is off); its badge is your unread count as a
participant. `RecordConversationAction::applyTo($action)` gives an action of your own the same behaviour.

- **The first message creates it.** Until then the window shows the record's draft (its address on the Chat page is a signed token,
  so a reload or Back/Forward comes back to it); nothing is stored when nobody writes. Two people writing the first message at once
  end up in the same conversation.
- **Who reads it:** anyone who may see the record in the panel they open the conversation in — among that panel's people
  (`->users()`), allowed into it (`canAccessPanel()`), of the conversation's tenant, the record's type registered in that panel's
  `->references()` and its `canView()` (the resource's policy, or `visibleUsing()`) true for them. They open and read it from the record
  without joining; it enters their chat list once they take part, and leaves it when they leave — reading on like anyone who may
  see the record (the whole history, its files, search), and joining again by writing or reacting.
- **Who takes part:** whoever writes (or reacts) joins (and gets bells and the digest from then on); a mentioned person joins with the message.
  "@" offers only people who may see the record (looked up as you type), so a mention never pulls in someone who may not read it. A
  participant who left is not brought back by a mention; they rejoin by writing.
- **Lost access** (`record_conversations.lost_access`, `->lostAccess()`) — what a participant keeps who may no longer see the
  record: its `canView()` turned false, the record is gone, they dropped out of the panel's people (`->users()`), lost
  `canAccessPanel()`, left the conversation's tenant, or the record's type is not registered in the panel they open it in:

  | | `hide` (default) | `read_only` |
  |---|---|---|
  | in the list, unread counters | no | yes (current participants; not one who left) |
  | open and read the history, download its files, search it | no | yes |
  | write, react, type, be mentioned | no | no (the composer is closed) |
  | bell, toast, sound, desktop notification, digest | no | no |
  | link to the record in the header | no | no |

  Someone who never took part and loses access simply cannot open it any more.
- **Read-only for some people:** `->canWriteInRecordConversationsUsing(fn (Model $record, Model $user): bool => …)` decides who of
  those who may see the record may write. Whoever gets `false` reads the discussion, its files and search, and is notified,
  but gets no composer and cannot react (reactions count as writing, as with `lost_access: read_only`); a mention still lets
  them in as a reader. The rule is asked with the panel the person opens the conversation in current, and for messages you
  send from code too: `ChatService::send()` refuses a person it says `false` for (`InvalidArgumentException`), so let a
  system account through.

  ```php
  ChatProPlugin::make()
      ->canWriteInRecordConversationsUsing(fn (Model $record, User $user): bool => $user->isStaff() || $user->is_system)
  ```
- **Who else is rung:** `->alsoNotifyInRecordConversationsUsing(fn (Model $record, Message $message, Collection $participants): iterable => …)`
  returns people beyond the participants to ring about a message — your moderators while none of them is in yet:

  ```php
  ChatProPlugin::make()->alsoNotifyInRecordConversationsUsing(
      fn (Model $record, Message $message, Collection $participants): iterable => $participants->contains(fn (User $u): bool => $u->isModerator())
          ? []
          : User::query()->where('is_moderator', true)->get(),
  )
  ```

  Of those, people who may see the record (in the panel they open it in) get the bell for that message; the author and the
  participants never (they have their own rule: the first unread message, mentions). They do not join until they write.
  Asked once per message sent, after it is stored.
- **Records merged, replaced or deleted:** `app(RecordConversations::class)`
  - `->move($from, $to)` — the conversation becomes `$to`'s (when `$to` has one already, the two are merged);
  - `->merge($from, $into)` — `$from`'s messages (with their reactions and files), participants and bells go into `$into`'s
    conversation, and `$from`'s is deleted. A person in both keeps one row: in if they are in either, read up to the lower
    pointer — nothing unread is lost, some merged-in messages may show as unread. Without a conversation of `$into`, `$from`'s
    simply becomes its own;
  - `->delete($record)` — the conversation goes for good, files included (`Events\ConversationDeleted`, reason `record`).

  Call them where `find()` would find the conversations: in the panel and tenant they belong to (a queued job: inside
  `ChatManager::withPanel()` and your tenant). Hook them to your model events, e.g. `static::deleted(fn (Event $e) =>
  app(RecordConversations::class)->delete($e))`.
- **Referenced, but not discussed, in a panel:** `->withoutRecordConversations([...])` on a panel's `ChatProPlugin` (type keys,
  resource or model classes) — records of those types are still attached and shown as cards there, but nobody who opens the
  conversation in that panel opens, lists, mentions it or is notified about it, and «Discussion» / «Discuss in chat» are not
  shown on the record page there. The only per-panel Chat Pro setting; other panels keep the discussion.

  ```php
  // OrganisationPanelProvider: organisations attach their events, staff discuss them in the admin panel.
  ->plugin(ChatProPlugin::make()->withoutRecordConversations([EventResource::class]))
  ```
- **In the window:** the header links to the record's page while you may open it; an empty discussion invites the first message
  ("everyone who can see this record can read it"); search hits name the record; a reader typing before joining is named in
  «… is typing».
- **«Discuss in chat»** (the free `DiscussInChatAction`) opens the record conversation instead of its "write to whom" form while
  `record_conversations.replace_discuss_action` is on (default; `->replaceDiscussAction(false)` keeps the free action) and the
  `add_subject…` migration has run. Both are read whenever the action is made. Your own chained calls on `DiscussInChatAction::make()` (`->label()`, `->icon()`, `->visible()` …)
  are applied after the switch and win over it.

## Realtime notes

| `FILAMENT_CHAT_REALTIME` | What changes with Chat Pro |
|---|---|
| `true` (Reverb, Pusher, Ably) | everything, including the typing indicator |
| `false` / polling | everything except the typing indicator |

- **Whispers are client events.** Reverb supports them out of the box; on Pusher Channels enable *Client events* in the app settings
  (they only work on private/presence channels — ours is private). Without it the indicator silently never shows.
- The channel needs `/broadcasting/auth`; the free chat registers it when your app has none.
- Chat Pro uses the `window.Echo` the free chat creates (`realtime.echo`); nothing extra to install in the browser.

## Security

- **Private disk, no direct links.** Attachments are never reachable through a public URL. They are served by
  `GET /filament-chat-pro/attachments/{ulid}` after checking that the signed-in person (found through the guard of every chat panel) can see the
  conversation — admins included: a conversation is its members'. Someone who left a group keeps the history but gets no file sent
  after leaving. A guest is redirected to the panel login (403 when the panel has none); an unknown id or a missing file is 404.
- **Only raster pictures (JPEG, PNG, GIF, WebP, AVIF) are shown inline.** SVG, HTML and every document are always sent as
  `Content-Disposition: attachment`, with `X-Content-Type-Options: nosniff` and a locked-down `Content-Security-Policy: sandbox`, so an
  uploaded file can never run in your origin. Add `svg` to the allow-list if you must — it will still only ever download.
- The file name goes through `filename*` (RFC 5987) with an ASCII fallback; the stored name is the ulid, never the client's, and its extension comes from the sniffed content type (the client's only if it is plain and not `php`, `html`, `svg`, `js` and the like; otherwise `.bin`).
- Content types are sniffed server-side; both the extension and the type must be on the allow-list.
- Who may download: someone who may `view` the conversation **in its panel** — among that panel's `->users()`, allowed into it
  (`canAccessPanel()`), of the conversation's tenant (in a record conversation: whoever may read it). A person who fits no chat panel
  at all (deactivated, excluded) gets 403 for every id, so the route never tells them whether a file exists.
- Sniffing reads the first 8 KB from the temporary file's stream (also on a remote temp disk) with libmagic. Formats whose type is
  decided deeper into the file read as a generic type (an Office file as `application/zip`) — the default list includes those.
- Names, snippets and file names are escaped everywhere; a search hit is built piece by piece with only `<mark>` as markup.
- The delete button is only an offer: the action re-checks the rule, the conversation and the message on the server. The ulid is
  looked up inside the open conversation, so a stranger's message cannot be reached by guessing.
- Add throttling to the download route if you need it: `routes.middleware` = `['web', 'throttle:120,1']`.

## Gotchas

- **The `notifications.data` column must stay Laravel's stock `text`.** The bell cleanup looks the body up with `LIKE` on the stored JSON; a MySQL `json` or PostgreSQL `jsonb` column re-serialises the value (spaces, raw unicode), so nothing would match and the bells would keep the deleted text.
- **Bells sent before free chat 1.18 are removed by text identity.** Since 1.18 a bell carries its message's ulid and goes by it. An
  older one has no message id, so it is deleted when it is a chat notification of this conversation, its title is a free-chat title template filled with exactly the message's author as the recipient's panel names them in the recipient's language (any locale: the request's, the fallback, the recipient's preferred one, every shipped or host-overridden one; the group title may be anything) and its body equals the message's
  preview exactly. Consequences, for those older bells only: two identical texts by the same author in the same conversation lose both bells; the bell of an
  edited message's original text and bells whose author was renamed since stay.

- **Both migrations are required** even if you switch a feature off: the message model gains `SoftDeletes` and an `attachments`
  relation, and every query then filters on `deleted_at`.
- **Livewire's upload limit applies first.** `livewire.temporary_file_upload.rules` defaults to 12 MB; raising `max_file_size` above
  it needs that setting raised too (and PHP's `upload_max_filesize` / `post_max_size`, and nginx `client_max_body_size`).
- **The message model and the window are swapped for Chat Pro's own** (`filament-chat.models.message`, `filament-chat.ui.window_component`)
  when the plugin registers — but only the free defaults are replaced. Your own subclass of `Asignua\FilamentChatPro\Models\Message` /
  `Livewire\ProChatWindow` is kept (and gets the Pro policy); any other class there makes registration throw a clear exception.
- Drag & drop of files stops at the conversation: the free chat's «drop a record link» overlay does not appear for files.
- A message that is only files cannot be saved with an empty text in the editor (the free chat refuses empty edits) — add a text or
  cancel the edit.
- A deleted message that was the latest of a conversation drops out of the list preview (the previous message shows) instead of
  «Message deleted» — for groups you left too; quotes and the feed do show the tombstone.
- **Temporary files.** Chat Pro deletes its temporary uploads once the message is stored. Whatever stays behind (a picked file never sent)
  is Livewire's `livewire-tmp` folder: Livewire cleans it after 24 hours on a local disk; on S3 add a lifecycle rule. Orphaned *stored* files
  (a crash between writing and committing) are removed by `php artisan filament-chat-pro:prune-orphans [--days=1] [--dry-run]` — schedule
  it daily.
- While a file is uploading, Send and Enter are blocked (with a hint); pending files are dropped when you switch conversation.
- The download route is registered when routes load: set `routes.prefix` / `routes.middleware` in the config, not in the plugin.
- The `uploads` property of the window is writable from the browser like any Livewire property; anything that is not a signed
  temporary upload is ignored.
- **Two «Discussion» buttons.** With `replace_discuss_action` on, a page that has both `DiscussInChatAction::make()` and
  `RecordConversationAction::make()` shows two buttons doing the same thing — keep one, or turn the switch off.
- **Settings are not per panel.** Different `ChatProPlugin` settings on two panels do not give two behaviours: the panel registered last
  wins for the whole installation (see [Several panels](#several-panels)).

## Upgrading notes

- **1.29** adds the [installed app options](#panels-as-installed-apps) (offline page, icon badge, `AppPushService`, manifest
  members). No migration; nothing changes until you set them.
- **1.28** adds `->agentMentionsRing(false)`, so bots never ring, even on a mention. Needs `asignua/filament-chat`
  ^1.25.0; no migration; the default is unchanged (a mention by an agent still rings).
- **1.27** adds `->agentMessagesCountAsUnread(false)` for unread counters and bells. Needs `asignua/filament-chat`
  ^1.24.0; no migration; the default is unchanged (agent messages still count as unread and ring).
- **1.26** adds `->agentMessagesInDigest(false)` for the email digest. No migration; the default is unchanged (agent
  messages still go into the digest).
- **1.25** adds `->agentRepliesClearWaiting(false)` for the support inbox. No migration; the default is unchanged (an
  agent message still answers a waiting conversation).
- **1.24** adds agent authors (nothing changes until you send one). Needs `asignua/filament-chat` ^1.23.0. Its new
  `add_agent_to_filament_chat_messages` migration is needed only for agent messages, nothing else changes without it: bump,
  `php artisan filament-chat:install`, `php artisan migrate`. See [Agent authors](#agent-authors-messages-from-a-bot-with-no-user-account).
- **1.23** adds Web Push (off by default). To use it: `composer require` bump, publish and run the new `create_filament_chat_pro_push_tables`
  migration (`php artisan filament-chat-pro:install --migrate`), then follow [Web Push](#web-push). Needs `asignua/filament-chat` ^1.22.
- **1.14** needs `asignua/filament-chat` `^1.17`. New optional migrations: `create_filament_chat_pro_inbox_tables` (inbox and
  reminders: `chat_conversation_states`, `chat_reminders`), `create_filament_chat_pro_pins_and_polls_tables` (`chat_pins`,
  `chat_polls`, `chat_poll_votes`), and the free chat's `add_system_to_filament_chat_messages` (system messages). Nothing
  changes until you switch the features on:

  ```bash
  php artisan vendor:publish --tag=filament-chat-pro-migrations
  php artisan vendor:publish --tag=filament-chat-migrations
  php artisan migrate
  ```

- **1.8** needs `asignua/filament-chat` `^1.12`. A host with one chat panel needs nothing besides the Composer bump
  (`composer require asignua/filament-chat-pro:^1.8 asignua/filament-chat:^1.12`): without the new migrations the chat works as
  before (apart from the access checks below), «Discuss in chat» and its form included. Record conversations (and the `replace_discuss_action` switch) start working once the free chat's
  `add_subject_to_filament_chat_conversations` migration has run. Publish the two new optional migrations and migrate:

  ```bash
  php artisan vendor:publish --tag=filament-chat-migrations   # the migrations you already have are kept
  php artisan migrate
  ```

  `add_subject_to_filament_chat_conversations` is required for record conversations, `add_panel_to_filament_chat_conversations`
  for `panels.scope = panel`. Then register `ChatProPlugin` on every chat panel. Behaviour changes to check: the typing channel now
  also needs `canAccessPanel()` and the `view` ability in the conversation's panel (stricter than 1.7); digest recipients are judged
  the same way, and a refused person's messages are marked as seen for the digest; once the subject migration has run, with
  `replace_discuss_action` on (default), «Discuss in chat» opens the record conversation. Free 1.12 locks `ChatWindow::$conversation` — a `ProChatWindow` subclass opens a
  conversation with `open()` (see the free chat's "Upgrading to 1.12").
- Chat Pro 1.x needs `asignua/filament-chat` `^1.3` (the extension seams), 1.2 needs `^1.5` (the incoming event). Upgrade the free chat first.
- 1.2 adds a migration, `add_digest_to_filament_chat_participants` (the digest pointer): `php artisan filament-chat-pro:install`
  publishes the missing ones, then `php artisan migrate`. The free chat 1.5 brings its own (`last_read_at`).
- Moving from the free chat to Chat Pro on an existing installation: install, run the migrations, add the plugin. Existing messages
  are unaffected; the `deleted_at` column is nullable.
- `ChatService::send()` (free 1.3) has a new optional fourth parameter; a published `pages/chat.blade.php` keeps the stock window and a
  published `chat-window` view has no hook places (see Installation).
- If your app rebinds `MessageRepository`, copy the optional trailing `?Closure $scope` of its read methods (free 1.3).

## Usage from code

```php
use Asignua\FilamentChatPro\Models\Message;
use Asignua\FilamentChatPro\Services\MessageDeletionService;
use Asignua\FilamentChatPro\Repositories\MessageSearchRepository;

app(MessageDeletionService::class)->delete($message, $user);          // throws InvalidArgumentException when not allowed
app(MessageSearchRepository::class)->search($user, 'invoice');        // Collection<Message>, newest first
$message->attachments;                                                // Collection<Attachment>; $attachment->url(download: true)
Gate::allows('delete', $message);
```

Public extension points: `ChatProPlugin` (the setters above), `Livewire\ProChatWindow` (extend it and set it as
`filament-chat.ui.window_component`), `Models\Message`, `Models\Attachment`, `Services\AttachmentService`,
`Services\MessageDeletionService`, `Services\SystemMessageService` (+ `Data\SystemLink`, `Data\SystemFile`), `Services\AgentMessageService` (+ `Data\ChatAgent`), `Repositories\MessageSearchRepository`, `Support\AttachmentHooks` (+ `Enums\AttachmentHook`), `Events\AttachmentDeleted`, `Events\MessageDeleted`, `Events\ConversationDeleted`, `Services\MessageExport`,
`Services\ConversationDeletionService`, `Support\TypingChannel`,
`Actions\RecordConversationAction` (`make()`, `applyTo($action)`), `Support\RecordConversations` (`find($record)`,
`findOrCreate($record, $author)`, `move()`, `merge()`, `delete()`, `mayView($conversation, $user)`, `urlFor($conversation, $user)`), and the route
`filament-chat-pro.attachment`.

## Translations

The interface ships in the same languages as the free chat — English, Ukrainian, German, Spanish, French, Italian, Dutch, Polish, Brazilian Portuguese, Turkish, Persian and Albanian, Armenian, Azerbaijani, Basque, Belarusian, Bosnian, Bulgarian, Catalan, Croatian, Czech, Danish, Estonian, Finnish, Georgian, Greek, Hungarian, Icelandic, Irish, Kazakh, Kyrgyz, Latvian, Lithuanian, Luxembourgish, Macedonian, Maltese, Norwegian (Bokmål), Portuguese, Romanian, Serbian (Latin and Cyrillic), Slovak, Slovenian, Swedish, Tajik, Turkmen and Uzbek
(47 in all) under the `filament-chat-pro::filament-chat-pro` namespace. A test keeps every language in step with the English keys, placeholders and plural forms. Override a string by publishing the translations (`--tag=filament-chat-pro-translations`) and editing the copy in
`lang/vendor/filament-chat-pro`.

## Styles

The stylesheet (`resources/dist/filament-chat-pro.css`, Tailwind v4, dark mode) is linked after the panel's theme like the free chat's;
no custom theme changes are needed. Rebuild it with `npm install && npm run build` when you change the views.

## AI agents

The package ships [Laravel Boost](https://laravel.com/docs/boost) guidelines (`resources/boost/guidelines/core.blade.php`) and a skill
(`php artisan filament-chat-pro:install --skill`) so a coding agent wires it up correctly.

## Testing

```bash
composer install
vendor/bin/phpunit
vendor/bin/phpstan analyse --memory-limit=1G
vendor/bin/pint --test
```

Trying it by hand (the workbench panel with both plugins, three seeded users, SQLite):

```bash
vendor/bin/testbench workbench:build
vendor/bin/testbench db:seed --class='Workbench\Database\Seeders\DatabaseSeeder'
vendor/bin/testbench serve --host=0.0.0.0 --port=8000     # /admin — alice@example.com, bob@, carol@ / password
```

A second chat panel, `/volunteer` (chat at `/volunteer/talk`), has the volunteers `ann@example.com` and `ivy@example.com` (inactive,
so she chats in `/volunteer` only); a note's view page has «Discuss in chat», which opens the note's discussion.

Chat runs on polling there (`FILAMENT_CHAT_REALTIME=false` in `testbench.yaml`); point it at a Reverb to see the typing indicator.

The browser parts (drag & drop, paste, the lightbox, the typing whispers) are JavaScript inside Blade and are not covered by the PHP
suite; the server side of each is.

## Changelog

See [CHANGELOG.md](https://github.com/asignua/filament-chat-pro-docs/blob/main/CHANGELOG.md).

## More plugins by asign

- [Chat](https://filamentphp.com/plugins/asign-chat) — realtime conversations inside the panel
- [Mail Log](https://filamentphp.com/plugins/asign-mail-log) — journal of outgoing mail
- [Record Lock](https://filamentphp.com/plugins/asign-record-lock) — stop two people editing the same record
- [Themes](https://filamentphp.com/plugins/asign-themes) — per-user and per-panel colour themes

All plugins: <https://filamentphp.com/plugins?q=asign>

## License

Filament Chat Pro is commercial software. See [LICENSE.md](https://github.com/asignua/filament-chat-pro-docs/blob/main/LICENSE.md).
