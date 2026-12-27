# StackChat

**Version:** 0.1.2

**StackChat** is a WoW: Forever addon that replaces WoW’s cluttered single chat box with clean, stackable windows that stay out of your way until you need them.

<!-- TODO: Add GIF showing StackChat notifications, expanding/minimizing chat windows, and hiding chats into Shared -->

- **Less screen clutter:** Chat windows start minimized and pop up brief notifications when new messages arrive. You can also hide WoW’s default chat box completely.
- **One button per conversation:** Keep Local, Guild, Officer, Party, Raid, Instance, General, Trade, Defense, Loot, System Messages, and individual Whispers neatly separated—plus pin your favorite custom channels and community streams.
- **Familiar controls:** `Enter`, `/`, `R` (Reply), `Tab` (switch chats), mouse-wheel scrolling over previews, right-click player menus, and Shift-click `/who` all work the way you expect.
- **Saved chat history:** Automatically remembers recent messages across `/reload` and logins, with Guild history shared across your characters in the same guild.

For the full technical breakdown of supported channels and WoW chat events, see [chat coverage](docs/chats.md).

## Install

### CurseForge (recommended)

Search for **StackChat** in the CurseForge app and click **Install**.

### Manual install

1. Download the latest release ZIP.
2. Extract it into your `Interface/AddOns` folder so the folder path ends at `Interface/AddOns/StackChat/StackChat.toc`.

### First-time setup

Launch WoW and open **Esc → Options → AddOns → StackChat** to adjust your layout, font size, saved history, pinned channels, or to turn on **Hide stock WoW chat**.

## Everyday controls

- **Open or minimize a chat:** Click a chat’s button to open or **minimize** its window. Minimizing closes the window while leaving its button in place, whether the chat is docked or floating.
- **Scroll a popup preview:** Hover over a docked or floating notification and use the mouse wheel to open its full history and keep it visible while you scroll.
- **Hide a chat you rarely use:** Right-click its button and choose **Hide**. That removes its button and moves the chat into the **Shared** menu so it stays out of your way. To bring it back, select it under **Show** in **Shared**—it returns to its previous docked or floating spot.
- **Keyboard shortcuts:** Press **Enter** or **/** to start typing, **Tab** to cycle through visible chats (skipping hidden ones), and **R** to reply to your latest whisper.
- **Control how new messages alert you:** Open **Options → AddOns → StackChat → \<Chat\>** and use **New messages while minimized or hidden** to choose whether incoming messages show a notification, open the window, or stay silent.
- **Friends list with default chat hidden:** When **Hide stock WoW chat** is enabled, click the **Social** icon next to the stack to open WoW’s built-in Friends tab. To move it independently of the stack, right-click it, choose **Unlock**, drag it where you want, then right-click and choose **Lock** to save its position.

## Whispers

By default, each player you whisper gets their own separate chat button, starting clean with no empty whisper windows cluttering your screen.

- **Stay unobtrusive:** Incoming whispers create a conversation for that player and show a brief notification without popping open the full history window. Press **R** (the default Reply key) to answer right away.
- **Automatic cleanup:** Conversations with no sent or received messages are removed after 3 minutes or as soon as you hide them (even if you had an unsent draft). Active conversations automatically hide into **Shared** after sitting minimized for 60 minutes without a new whisper, and return to the stack (minimized) if either of you whispers again.
- **Finding and deleting conversations:** Under **Show** in **Shared**, choose **Whispers** to browse both hidden and minimized conversations, newest first, with the date of the last message (a dash means no date is available; dates are kept even if history saving is off). Click a player to open the chat, or choose **Delete** to remove that conversation and its StackChat history.
- **Restored on login:** Reloading or logging back in restores your character’s whisper conversations—including hidden ones and older saved history. Temporary or unidentifiable contacts are session-only.
- **Prefer one combined Whispers chat?** Turn off **Separate whispers by player** in StackChat settings and `/reload`.

## Saved chat history (scrollback)

Guild, Party, Loot, and Whispers save their last **50** messages by default.

- **Customize the limit:** Use **Max saved messages** in the main StackChat settings to pick any limit from `1` to `500` per chat (per conversation for Whispers). You can also toggle saving on or off in each chat’s settings.
- **Clean session dividers:** Past messages only load when you open the history window—not when a notification appears. Each new session starts with a `---` divider, followed by the date if the day changed.
- **Shared vs. per-character:** Guild history is shared across all of your characters in the same guild. Party, Loot, and Whispers are saved per character.
- **Privacy & saving notes:** Messages are stored locally in WoW’s `SavedVariables` files—don’t share those files if you want to keep your chat private. Blizzard-restricted messages and temporary/unidentifiable whisper contacts aren’t saved. History saves at most once per second, so messages received right before you `/reload` or log out may not be saved.

<details>
<summary>Development and releases</summary>

StackChat targets WoW: Forever (interface `16001`).

Run `nix develop` for Node.js, Lua 5.1, and workflow linting. Run `node --test scripts/*.test.mjs`, `node scripts/check-version.mjs`, and `lua tests/chat-visibility.lua` before opening a PR. Every commit must update `CHANGELOG.md`; keep version metadata unchanged in PRs after the initial versioning adoption.

`VERSION` is the source of truth. Bump patch for fixes, minor for backward-compatible features, and major for breaking changes. Pre-releases append `b0`, `b1`, and so on. From a pre-release, `dev` increments the suffix and `prod` removes it without bumping the numeric version again. Published versions, tags, and assets are immutable.

The repository owner creates releases with `node scripts/release.mjs <prod|dev> [patch|minor|major]` from a clean `main` that includes the current upstream `main`. Local commits intended for the release can be included in the same push. The helper defaults to `patch`; it updates metadata and the changelog, then creates a local commit and annotated tag. It never pushes. If the owner authorizes publishing, push `main` and the tag atomically to the upstream repository; the tag triggers GitHub publishing.

</details>
