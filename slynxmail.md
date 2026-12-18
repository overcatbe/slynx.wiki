<!-- made by tools/wiki-sync from data/doc/programs.md in the slynx repository: change it there -->

# slynxmail: your mail

Simple, on purpose. Every mailbox and every folder in one list, newest first; no conversations.
On top: which mailbox, which folder (Inbox, Sent, Drafts, Archive, Junk, Trash; a single
mailbox's other folders by name), **Unread**, and a search (sender, receiver, subject). A click
opens a mail under the list, as text: HTML mail is made text to read, and nothing is fetched from
the web (no pictures, no "it was opened" for the sender). Its attachments: the ⤓ at a row's end saves
it into Downloads (never over a file that's there); a double click (or Enter) opens it: a copy only
you can read, gone when slynxmail closes, checked first for what it really is (a name can lie):
programs and scripts never open from a mail, pictures and PDFs open in slynxview, anything else in
your program for what it really is. Web addresses in a mail are links (a click asks first, with the
name it really goes to large; then your browser). **Private HTML** and **HTML full** (over a mail that has
HTML) show it as its sender made it, cleaned, in a browser window locked for it: a profile of its
own, no JavaScript, no cookies. Private HTML loads nothing from the web (its built-in pictures only);
HTML full loads its pictures from the web too (and only pictures; 1 × 1 trackers never), so the
sender learns you opened it. A link in it asks the same way. Firefox or Chromium: slynxsys →
Programs → slynxmail. Right click → **Source in slynxedit**: the mail as it came. The edge between the list and the mail is a grip.

Several at once: Ctrl + click picks one more, Shift + click (or Shift+Home/End) everything from
where you are to there, or press and drag over the rows; Ctrl+A picks them all. Right click on a
mail (or on what's picked): **Reply**, **Reply all**, **Forward**, **Mark as read** or unread,
**Archive** (A): into the mailbox's Archive folder (made if it has none), **Trash it** (Del): into
the mailbox's Trash folder (in the Trash already: gone for good, asked first), in the Trash **Back
to …**: back where it was (the folder slynxmail trashed it from; else the Inbox), **Delete now**
(Shift+Del): gone on the server straight away, no Trash, no undo, asked first; or **Spam**: deleted now, and its sender goes on
your spam list (~/.config/slynx/mail-spam): their mail is deleted as it comes, in every mailbox's
Inbox and Junk; and its domain too: other mail from @there goes into Junk (not for big free-mail
domains, yours, or ones you've written to: then only the address). Mailboxes ▾ → **Spam list…**
shows what's on it, searchable, × takes an entry off. On the row under the mouse: ☆ (important: a ★ in the list, as other mail programs
show it too), ⊘ spam and the bin: trash it; on a picked row they act on all picked. A starred mail is
never deleted by the way: deleting (or spam) asks about it, and in a group the others go first. The
Mailbox column shows only with all mailboxes; slynxmail opens on the inboxes. The **Trash**, as in
millerSX: a cat asleep while every mailbox's Trash is empty, being sick when there's something (or
the bin); a click shows the Trash folders, a right click **Empty trash…** (starred mails stay).
slynxsys → Programs → slynxmail picks the cat or the bin and can empty it by itself every so many
days (off at first). **Sync now** (F5)
fetches new mail at once (else every 5 minutes, while slynxmail is open).

**Write…** (Ctrl+N), and over an open mail **Reply** (Ctrl+R), **Reply all** (Ctrl+Shift+R) and
**Forward** (Ctrl+L), each in a window of its own: From (which mailbox), To, Cc and Bcc (addresses with
commas between; Bcc gets it unseen by the others, only your copy in Sent shows it), Subject, the text, and attachments (Attach…, or files dropped on the window; 25 MB
at most). Your answer goes on top, your signature under it, the mail you answer quoted below; a
forward takes the mail's attachments along. **Send** (Ctrl+Enter) hands it to the mailbox's SMTP
server; a copy goes into its Sent folder, and the mail you answered is marked answered. Closing a
window with text in it asks first: nothing is kept as a draft. Each mailbox's **signature** is in its
window (Mailboxes ▾), Thunderbird's come along with the import; in a mail you read, the signature
(after the "-- " line) is quieter.

The text is written in the normal font, no line numbers: Ctrl+Z takes back (word by word),
Ctrl+Shift+Z or Ctrl+Y brings it back, Ctrl+F finds and F3 finds the next one. Web addresses turn
into links while you type. AIcoveSX's persona fields and its writing window write the same way.

In a mail you read, the header can be selected and copied too, and mail addresses are links: a click
or a right click gives **Write to …** and **Copy address**; a right click on what you selected copies
it. To, Cc and Bcc suggest addresses while you type: your contacts first, then the people you write to,
then those who write to you (never the spam list, never no-reply addresses); after a comma, the next one.
slynxmail also takes mailto: links (from a web page): the slynxmail that runs opens a new mail with
To, Cc, Bcc, Subject and text filled in; nothing else from the link is taken (no attachments), and
you send it yourself. To make it the program for such links, pick it in your browser.

**Mailboxes ▾**: each mailbox in a window of its own (its servers, user, encryption, password),
**Add a mailbox**, and **From Thunderbird**: its IMAP mailboxes with one click, their passwords too
(into the keyring) when Thunderbird has no primary password. POP3 and Local Folders are left out.
Passwords never go into a file: the keyring keeps them. No keyring running (another desktop, a build
without slynx-keyring): slynxmail asks for the password at start and keeps it only while it runs.
The eye beside a password field shows what you typed. **Check connection** in a mailbox's window
tries what's in the fields (logs in and out, saves nothing, sends nothing) and says how it went, for
incoming and outgoing. Plain IMAP and SMTP with a password; no
Gmail, no Outlook (they want their own logins).

Each mailbox syncs on its own, every 5 minutes (slynxsys → Programs → slynxmail: Look for it every …)
and on **Sync now** (F5). New mail can be told as a notification there too (Tell me: off, from
everyone, only from people you wrote to; off at first): unread, in the inbox, arrived while
slynxmail runs. While slynxmail runs it's in the tray: its logo, the unread mails in the inboxes as
a number on it; a click brings slynxmail to the front. The window is never hidden: minimised, it's
in the bar like any window, and closed, slynxmail ends, its tray icon with it. The list comes from the
copy in ~/.cache/slynxmail, so it's there at once, offline too. A refused login isn't tried again by
itself (servers lock you out): fix the password, then Sync now.

**Contacts** (the button beside Write…, or Ctrl+Shift+C): your contact book. A card holds a name,
email addresses, phone numbers and postal addresses (each private, work or other), websites, an
organisation and job title, a birthday, an anniversary and a note; no pictures. **New…** (Ctrl+N),
a double click changes one, Del or a right click deletes; the search finds anything on a card. In a
mail you read, a right click on an address: **Add to contacts…** (name and address filled in), or
**The contact…** when it's in the book already. **Import…**: a .vcf (any vCard: Thunderbird, a
phone, Apple) or a .csv (Google's or Outlook's export; Google: contacts.google.com → Export →
vCard): you see who's in the file and tick who comes in; who's in the book already isn't ticked.
**Export ▾**: everyone, or the ones picked, into a .vcf only you can read. **Duplicates (n)** shows
two cards that look like one person (an address in common, or the same name) side by side: **Merge**
makes one card with everything from both (nothing is lost: what has no second place, such as another
birthday, goes into the note), **Keep both** never asks about these two again. Nothing is ever
merged by itself. **Block…** (a right click) puts a contact's addresses on the spam list: their mail
is deleted as it comes, the card stays unless you tick it away; only the addresses, never their
domain. The other way round, a domain on the spam list never sends a contact's mail into Junk.

**Tags** are yours, and they are groups: there are none until you make one, each with a name and a
colour. A right click on mails → **Tag ▸** puts their sender into that group (or out of it): every mail
from them, old and new, shows the group's colour at once, and a sender in two groups gets both colours.
A sender who isn't a contact yet becomes one right then, with the group on the card (the card's **Tags**
line shows and changes them too). Mail from a mailing list counts as from its list, not its address:
GitHub sends every repository's notifications from one address, so tagging an overcatbe/slynx mail puts
the list overcatbe/slynx into the group (a contact of its own), and other repositories stay as they are. An open mail shows its tags over its subject; a click on one lists all mail with that tag. Your tags never leave this computer: they are on your contact cards, and nothing is written onto
the mails or the server. **New tag…** in that menu makes one. With your first tag, a **tag picker** comes into the bar beside
the folders, as the mailboxes have: Every tag or one of yours (its colour as a dot) shows only its mails;
at its end New tag… and Tags… (slynxsys → Programs → slynxmail → Tags: rename, colour, order, where the
first one colours a row first, and delete, off the contacts and the mails too).

The book is one sealed file (~/.local/share/slynx/contacts/book, AES-256-GCM): without its key nobody
can read it, not even the names. The key is in your keyring (slynx-keyring, gnome-keyring, KWallet,
KeePassXC: any that speaks the Secret Service), so the book opens by itself. With no keyring the book
gets a password of its own (12 characters at least), asked for when Contacts opens. A lost key or
password means a lost book: Export is the backup. slynxcal shows the birthdays and anniversaries.

All programs: [Programs](Programs)
