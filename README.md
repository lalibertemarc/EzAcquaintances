# EzAcquaintances

A roleplay contact book for WoW Forever and Classic Era. The addon logs who you met; you write who they are.

Forever's Recent Allies list is handy for finding who you just played with. EzAcquaintances takes that idea further: it keeps people for as long as you like and lets you write down who they are to your character, without filling up with every passerby: only meaningful contact counts.

## Recent faces (automatic)

Someone lands in **Recent faces** when you:

- group with them (parties and raids),
- whisper each other, both ways, within 10 minutes,
- trade with them,
- duel them (either of you asks),
- they buff you (the game names the caster when it's your target or in your group, as when you ask with Buff Me Please; Classic Era also catches anyone in range through the combat log), or you thank your target with Buff Me Please's thanks button,
- they emote at you (`/wave` at you, or an `/e` line with your name in it),
- you target them and you both speak in `/say` within a minute.

For each person it keeps where and when you first met (zone, subzone, date) and how, when you last saw them, how many times you've met (contacts more than 30 minutes apart), and their race, class and level when the game tells us (targeting, mouseover, group, chat). Names the game hides (Forever dungeons and raids) are skipped. EzAcquaintances never sends chat.

Recent faces you never add to the Book are forgotten after 14 days.

## The Book (by hand)

Click **Add to book** and fill in:

- **Known as**: an alias or title,
- **Relationship**: stranger, friend, rival, sweetheart, employer...,
- **Tags**: ally, rival, suspicious, owes me gold, ... or type your own,
- **Note**: free text.

People in your book show your alias, relationship, tags and the start of your note on their tooltip, and a small badge by the target frame while you target them (drag it where you like, click it to open them in your book). Party and raid members out of sight show their zone on their tooltip too.

Right-click a name in the list to target them when they're nearby (out of combat; you keep your current target if they aren't in view). Middle-click a name, or the Whisper button on their page, puts a link to them in chat: click it to whisper them (you write and send it yourself). With EzAccent, EzOOC or EzTongues loaded, right-click the Whisper button to whisper in your accent, out of character or in a tongue: that addon's box opens on a whisper to them, and the way you pick stays the button's (and middle-click's) usual one.

Each character keeps its own book. An account-wide index remembers which of your characters met whom, so the book can tell you "Bob met them 2026-09-10 in Goldshire".

## Guild tab

The **Guild** tab lists your guild's roster: name, rank, level, class, the zone of who's online and when the others were last on. Online members come first; click a column header to sort by it (again to reverse), and use the filter button for who's online, new this week, inactive 14+ days or in your book. The search box looks through names, ranks, classes, zones, guild notes and what your book says about them.

The **Joined** column comes from the "X has joined the guild." line: the day is remembered when you're online for it. Members already there when your book first read the roster show "before" that day, and someone who joined while you were away shows "by" the day you first saw them in the roster. Nothing is made up.

Members in your book get a gold mark and show your alias, relationship, tags and note on hover. Click a member to open them in your book (someone new lands in Recent faces, first met in "<Your Guild>"), middle-click to whisper them, right-click to target them when they're nearby (out of combat). The tab only reads the roster: no invites, promotions, kicks or chat. Classic Era's roster leaves offline members out while Blizzard's guild window has "Show Offline Members" unticked; the tab tells you how many are hidden.

Other addons can add a tab of their own to the book with `EzAcquaintancesAPI.AddTab` (see the end of `UI.lua`).

## Commands

| Command | |
| --- | --- |
| `/acq` (`/ezacq`) | open or close the book |
| `/acq add [name] [note]` | add someone (or your target) to the book |
| `/acq note <name> <text>` | set their note (empty clears it) |
| `/acq tag <name> <tag>` | toggle a tag; a new word becomes a tag of your own |
| `/acq forget <name>` | remove them completely |
| `/acq who <name>` | print what you know about them |
| `/acq guild` | open the Guild tab |
| `/acq icon`, `minimap`, `badge`, `tooltip`, `quiet` | toggle the launcher icon, minimap button, target badge, tooltip line, new-face messages |
| `/acq reset` | reset window, icon, minimap button and badge positions |

Names with a surname go in quotes: `/acq note "Sephrina Gam" owes me 5g`. A first name alone works too.

Key binding: Options > Keybindings > EzAcquaintances. The book also opens from the launcher icon above the chat, the minimap button (drag it around the minimap's edge) and, in Forever, the addon drawer by the minimap; right-click any of them for options, where each way of meeting someone can be switched off and the launcher icon and minimap button can be hidden.
