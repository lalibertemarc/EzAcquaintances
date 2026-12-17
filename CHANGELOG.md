# EzAcquaintances

## v1.1.4

- **Fixed an error when pressing R to reply** after whispering someone from the book with the "Chat" way. Opening the chat box from the book upset the game's reply-to list. Whispering the "Chat" way now puts their name in chat as a link: click it to whisper them. The EzAccent, EzOOC and EzTongues ways open their own boxes as before.

## v1.1.3

- **Lighter on memory.** The Guild tab no longer rebuilds the whole roster every time the game updates it (that alone was ~190 KB of throwaway data per update in a 250-member guild), and hovering over strangers or showing their tooltip no longer costs anything.
- Listed under **Roleplay** in the game's AddOns list, next to other roleplay addons.

## v1.1.2

- **Middle-click to whisper works again** on the Book, Recent faces and Guild tabs. The hidden button that lets you right-click to target someone was catching the middle click and doing nothing with it. Whatever you have on middle mouse (a ping, by default) no longer goes off too while you point at someone in the book; it works as usual everywhere else.
- The book's search box and tag filter now sit in their own row over the list: with the Guild tab and other addons' tabs the top bar had no room left for them.

## v1.1.1

- **Two people with the same first name are now two people.** Meeting a second Grim (say, Grim Sharpeye and Grim Wolfspeaker) used to land on the first Grim's page and could swap their surname. The book now goes by full name, so each Grim keeps their own page, notes and tags, and "your Bob met them" only shows for the right one. Your book is moved over by itself at login.
- Pages that were already merged before this fix can't be pulled apart: if a page mixes two people, keep it for one of them and meet the other again.
- In slash commands, a first name that fits more than one person asks for the full name in quotes: `/acq note "Grim Sharpeye" owes me 5g`.

## v1.1.0

- **Guild tab.** Your guild's roster right in the book: name, rank, level, class, the zone of who's online and when the others were last on. Online members come first; click a column header to sort by it, and filter on who's online, who's new this week, who's been away 14 days or more, or who's in your book. A search box finds names, ranks, guild notes and your own notes.
- **Join dates.** When someone joins while you're online ("X has joined the guild."), the tab remembers the day. People who were already in the guild show "before" the day your book first read the roster, and anyone who joined while you were away shows "by" the day you first saw them: no made-up dates.
- **Write about your guildmates.** Members in your book show their alias, relationship, tags and note on hover. Click a member to open them in your book (someone new lands in Recent faces, so you can add a note right away). Middle-click whispers them, right-click targets them when they're nearby, as in the book.
- The tab only reads the roster: it never invites, promotes, kicks or sends anything. `/acq guild` opens it.
- In Classic Era, if Blizzard's guild window hides offline members, the tab says how many are hidden: tick "Show Offline Members" there to see them all.

## v1.0.0

- **Remember who you roleplayed with.** People you group, trade or duel with, who buff you (or you thank with Buff Me Please), whisper back and forth, who emote at you (or name you in an `/e` line), or who you target and talk to in `/say` land in **Recent faces** with where and when you first met, when you last saw them, how often you've met and their race, class and level when the game tells us. Nothing is ever sent to chat.
- **Your book.** Add a face to the **Book** with one click and write who they are: a "known as" alias, a relationship, tags (ally, rival, owes me gold, ... or your own) and a free-text note. Faces you never add are forgotten after 14 days.
- **On their tooltip.** People in your book show your alias, relationship, tags and note on their tooltip, and a small badge by the target frame while you target them (click it to open them in your book).
- **Where's my group?** Hovering a party or raid member who's out of sight shows their zone on their tooltip.
- **Right-click a name in the list to target them** when they're nearby (out of combat).
- **Whisper them from the book:** the Whisper button on their page, or middle-click their name, opens a whisper to them (you still write and send it yourself). With EzAccent, EzOOC or EzTongues loaded, right-click the button to whisper in your accent, out of character or in a tongue instead: their box opens on the whisper, and the way you pick becomes the button's (and middle-click's) usual one.
- **One book per character,** and your other characters' meetings show up too: "Bob met them in Goldshire".
- `/acq` (or `/ezacq`), a key binding (Options > Keybindings > EzAcquaintances) or the draggable icon opens the book; right-click the icon for options, where each way of meeting someone can be switched off. `/acq add`, `note`, `tag`, `forget` and `who` work from chat.
- **Minimap button and addon drawer.** The book also opens from a minimap button (drag it around the minimap's edge) and, in Forever, from the addon drawer by the minimap; right-click either for options. The launcher icon and the minimap button can each be hidden on the options page or with `/acq icon` and `/acq minimap`.
