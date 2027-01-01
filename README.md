# NizhalBot user guide

NizhalBot is a security bot for Discord servers. It checks the links and files people post, removes the dangerous ones, and tells you why. It also protects the server against raids, spam and stolen admin accounts.

- [For members](#for-members)
- [For moderators](#for-moderators)
- [For server owners](#for-server-owners)
- [Privacy](#privacy)
- [Questions and problems](#questions-and-problems)

Want to run your own copy or see how it works inside? Go to the [source code](https://github.com/GokulNathReddy/DiscordLinkScannerBot).

---

## For members

You do not have to do anything. Post as usual.

### Why did my message disappear for a moment?

The server may use **Hold** mode. The bot takes a message with a new link or file down, checks it, and posts it again under your name and picture. This usually takes a few seconds. A file that nobody has ever scanned can take a few minutes.

A reposted message has an **APP** label next to your name. You cannot edit it, because the bot posted it. Links that were checked recently are left alone.

### What do the small lines under a message mean?

| Line | Meaning |
|---|---|
| 🛡️ checked: no threats found | Nothing bad is known about it. A good sign, not a guarantee |
| ⚠️ New link | No antivirus engine has seen it yet. Be careful |
| ⚠️ 1 of 90 engines flagged... | Often a false alarm, but be careful |
| ℹ️ VirusTotal could not be reached | Only partly checked |
| 🔒 password-protected | Antivirus cannot look inside. Open it only if you trust the sender |

### Check a link before you open it

- `/scan` and paste the link. Only you see the answer.
- Right-click a message (on a phone: press and hold), then **Apps** → **Scan links**.

You get a risk score from 0 to 100 and the reasons for it. This also works for links from other places, such as a direct message or an email.

### My message was removed

The bot sends you a direct message with the reason.

- **Dangerous link or file:** if you did not send it, someone else is using your account. Change your password right away, which signs out every device. Then turn on two-factor authentication.
- **Suspicious link:** this does not count against you. If it is a mistake, ask a moderator to allow the site.

Three dangerous links, blocked sites or server invites within one minute lead to a 24-hour timeout.

### Going away?

If your server uses the AFK feature, write `nizal afk` and a reason, for example `nizal afk lunch`. The server may have chosen other words. The bot answers people who mention you, and tells you how many pings you missed when you write again.

### Commands for everyone

| Command | What it does |
|---|---|
| `/scan` | Check a link |
| `/stats` | What the bot checked and removed on this server |
| `/help` | Short overview |
| `sudo help` | List of terminal-style commands |
| `sudo whoami`, `sudo whois @user` | Account information |
| `sudo pwd`, `sudo neofetch` | Channel, server and bot information |

---

## For moderators

### Commands

| Command | Same as | Permission |
|---|---|---|
| `/kick` | `sudo kick @user reason` | Kick Members |
| `/ban` | `sudo ban @user reason` | Ban Members |
| | `sudo unban user-id` | Ban Members |
| `/timeout` | `sudo timeout @user reason` (24 hours) | Timeout Members |
| | `sudo antitimeout @user` | Timeout Members |
| | `sudo cat timeout.txt` (list of timeouts) | Timeout Members |
| | `sudo purge 20` (delete up to 100 messages) | Manage Messages |
| | `sudo snipe` (last deleted or edited message here, if the server turned it on) | Manage Messages |

You can only act on members whose highest role is below yours.

To post a link without a check, write `//` after it: `https://example.com //`. This works for administrators and for members with Manage Messages.

### The threat log

Every removal is reported in the threat log channel, with the member, the reasons and the risk score. Links there are written as `hxxps://site[.]com`, so nobody opens them by accident.

- **Allow button:** appears under *suspicious* links. An administrator can press it when the bot was wrong. The site is then allowed on your server.
- **🕰️ Older link removed:** the link passed its first check but is now on a phishing list. Someone may have opened it, so a short warning in the channel is a good idea.
- **❗ or "act now":** the bot could not do something, usually because of a missing permission or a role above its own. Please do it yourself.

### 🚨 Red alert

This report means that someone advertised child abuse material, or that several accounts advertised the same Telegram channel. The post is already gone and the account is timed out. The report does not show the post, and you do not need to look for it.

1. **Do not open, save, screenshot or forward anything,** not even as proof.
2. **Report the account.** Send the IDs from the report to [Discord](https://dis.gd/request) and to [report.cybertip.org](https://report.cybertip.org) or your local police. In India: [cybercrime.gov.in](https://cybercrime.gov.in).
3. **Press a button.** **Ban** removes the account. **Mistake: end the timeout** is for a wrong alarm. The account may have been stolen, so its owner may be a victim too.

If the report says **Not done**, the bot needs your help, for example because the account belongs to your staff.

---

## For server owners

### Setup in five minutes

1. **Move the bot's role up.** Server Settings → Roles. Put it above every role it should be able to moderate.
2. **Create a private channel** for the threat log, visible to moderators only.
3. **Run `/setup`.** Choose the channels, turn modules on or off, then press **Save & Apply**.
4. **Test it.** Post `https://example.com`. It should come back with a 🛡️ or ℹ️ line, or stay as it is.

Links and files are checked and Red alert works as soon as the bot joins. Anti-raid, anti-nuke, anti-spam and the logs start after you save `/setup` once.

### Hold or Live?

| | Hold (default) | Live |
|---|---|---|
| What members see | Message disappears, comes back after the check | Message stays, disappears only if it is bad |
| Dangerous link is visible | For a moment | For a few seconds |
| Best for | Public servers | Active chats with people you know |

Some messages are always checked in place, because they could not be restored exactly: forwarded messages, messages with stickers or polls, and very large files.

### Modules

| Module | What it does | Commands |
|---|---|---|
| URL Scanner | Checks links against phishing lists, looks for tricks in the link itself, and asks VirusTotal | `/setup` |
| File Scanner | Finds disguised programs and malware, up to 32 MB per file | `/setup` |
| Anti-Raid | Locks the text channels when many suspicious accounts join, and kicks accounts younger than 7 days | `/antiraid enable`, `disable`, `unlock` |
| Anti-Nuke | Someone who deletes channels or bans members in bulk loses their roles and gets a timeout. Unknown bots are kicked | `/antinuke enable`, `disable` |
| Anti-Spam | Deletes spam and warns three times, then gives timeouts | `/antispam enable`, `disable`, `ignore` |
| Red alert | Removes adverts for child abuse material and times out the account. Always on. `enable` also blocks these posts and Telegram links before anyone sees them | `/redalert enable`, `disable`, `status` |
| Bots and webhooks | Removes known scam links that other bots and webhooks post. Always on. Deletes a webhook that keeps posting them | |
| Honeypot | A channel only spam bots write in. Whoever posts there is removed and their messages of the last week are deleted | `/setup`, `/honeypot deploy` |
| AFK | Answers for members who are away | `/afk_feature enable`, `disable` |

After a raid, the lockdown stays until you run `/antiraid unlock`. That restores the permissions each channel had before.

### Allow or block a site

| Goal | Command |
|---|---|
| Never check a site | `/domains add` → Allowlist |
| Always remove a site | `/domains add` → Blacklist |
| Undo | `/domains remove` |
| See both lists | `/domains list` |

Subdomains are included: `example.com` also covers `shop.example.com`.

Telegram links (`t.me`) are blocked by default, because scammers use them a lot. To permit them, add `t.me` to your allowlist. Invites to other Discord servers are removed unless an administrator posts them.

### Permissions

The bot works without Administrator. It needs: View Channels, Send Messages, Send Messages in Threads, Embed Links, Attach Files, Read Message History, Manage Messages, Manage Webhooks, Kick Members, Ban Members, Timeout Members, Manage Channels, Manage Roles, and **View Audit Log**. Without View Audit Log, anti-nuke cannot see anything.

`/redalert enable` also needs **Manage Server**. It is optional: without it, these posts are removed right after they appear instead of before.

---

## Privacy

- **Links** that are not on a phishing list are looked up at VirusTotal. New ones are submitted, and other VirusTotal users can see them. Do not post private links, such as password resets, in any chat.
- **Files** are first compared by fingerprint. Only files that VirusTotal has never seen are uploaded. Images, videos, audio and plain text files are never uploaded.
- **Stored for 72 hours:** the site name and a fingerprint of posted links, with the message and user ID. This lets the bot remove links that turn out to be dangerous later. The full link is not stored.
- **Kept in memory for up to an hour:** the text of the last deleted or edited message per channel, if `sudo snipe` is on. If a delete log channel is set, the text of deleted messages is also copied there. Pictures and files are never shown again, only their names.
- **Stored until removed:** server settings, domain lists, AFK status, the timeout list and daily totals.

---

## Questions and problems

**The bot removed a harmless link.** Press **Allow** in the threat log, or use `/domains add` with the Allowlist.

**A dangerous link was not removed.** Delete it and block the site with `/domains add` and the Blacklist. No scanner knows every scam, especially in the first hours.

**It does not react at all.** Check that it is online, can see the channel, and that the module is on in `/setup`.

**It says it cannot kick or time out someone.** Move the bot's role above that member's highest role. Nobody, bots included, can act on the server owner.

**Messages are not reposted under the member's name.** The bot needs Manage Webhooks in that channel. Without it, messages stay up while they are checked.

**The server is locked and nobody can write.** That is the raid lockdown. Run `/antiraid unlock`.

**Can it read QR codes or text in pictures?** No. Do not scan QR codes from people you do not know, above all when they promise something free.

**Does it cost anything?** No.
