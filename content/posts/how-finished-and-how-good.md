---
title: How finished, and how good
description: A polished note can be slight, and the best idea in the vault can be three rough paragraphs. So which notes in an Obsidian vault are ready to publish, and which are worth finishing?
date: 2027-02-24
pdf: /pdf/how-finished-and-how-good.pdf
---

I write in Obsidian, and some of what I write becomes posts on four small websites. The vault is the only place any of it lives: there is no CMS, no second copy to keep in step, and no draft folder on a server. Two properties in the frontmatter and a handful of rules do most of the work, and any Obsidian user who publishes from a vault can borrow them.

## The vault is the source, and publishing runs one way

Notes flow from the vault to a site's repository to the public site, and nothing flows back. If I fix a typo in a published post, I fix it in the note. A fix made on the site is gone at the next publish.

That one-way rule makes a second rule possible: a publish reconciles instead of appending. Each publish rebuilds a site's whole set of posts from the vault's current state, and the diff in the site's repository shows what changed—posts added, edited, and removed. I never have to remember what went out last time. The vault says what should be live, and the publish makes the site match.

Appending would let the two drift apart. A post I took back in the vault would stay live, and a fix made on one side would never reach the other. Reconciling makes taking a post down an ordinary step: when a note leaves `status: publish`, its post comes off the site, and the publish refuses to remove anything until I say so. One source also means one place to search, one history, and one set of links. Whatever I know about a post, I can learn from its note.

The vault is also private by default. Nothing leaves because of where it sits or what it links to. One property decides: `status: publish`. A note without it stays home, however finished it is.

## Obsidian syntax is the central problem

What I write in Obsidian is not what a static site generator reads. Wikilinks, `![[image.png]]` embeds, callouts, `==highlights==`, and `%%comments%%` mean nothing to Hugo, which builds my sites. So publishing is mostly translation, and a few choices in it are worth borrowing.

**Code is never rewritten.** The publish first splits a note into prose, code, blockquotes, and comments, and only the prose and blockquotes are transformed. A note that explains wikilink syntax inside a code block keeps its `[[brackets]]` literal. A publish that ran over the whole body would rewrite them.

**A link exists only if its target is live.** A wikilink becomes a real link only when the note it points to is itself `status: publish`. Otherwise it degrades to its display text. I link freely inside the vault, and the published post shows only the links a reader can follow.

**Comments are dropped, and callouts survive.** `%%comments%%` are mine and never leave. A callout becomes a shortcode carrying its Obsidian type, so on my main site `> [!warning]` still looks like a warning.

**Images need unique names.** An embed names a file by its basename, so two `diagram.png` files in different folders make the reference ambiguous. The publish warns and skips the image instead of guessing.

**A retitle can move a URL.** In my vault the `title` property is the source and the filename follows it: a plugin renames the file from the title on command, and never the other way around. A post's URL comes from its filename, so renaming a published note would change its address. A `slug` property pins the URL instead, and a note that carries one keeps its address through any number of title changes. Obsidian's `aliases` never become redirects; they stay in the vault.

## Some fields must never leave

A note bound for a site carries properties that are nobody's business but mine: how far along it is, my private rating of it, and a line on what it needs next. These never leave the vault.

Hugo, which builds my sites, would ignore every one of them. The reason to hold them back is that each site's source is a public repository, where anyone can read a post's frontmatter as I wrote it. So the publish passes a post only the fields named on a short list—the title, the description, the date, the URL slug, and two the site's templates read—and everything else stays home. I started the other way, with a list of fields to remove, which is the convenient choice and the dangerous one: a private property I invented tomorrow would be public until I remembered to add it. A list of fields to keep fails safe. Its cost is the opposite mistake, a new public field that never arrives until I name it, and that shows up as a missing feature, not an exposed note. If you build something like this, point your list that way before you add a private field you care about.

## The ladder: how finished a note is

`status` does two jobs. Downstream, `status: publish` is the gate. Upstream, on a writing note, it records how far the piece has come: `draft`, then `develop`, then `review`. Promotion is by hand, one rung at a time, and the rungs are earned by what is on the page, not by the idea's promise.

Before a note gets a rung at all, it has to belong on the ladder. Lookup material kept only for me is reference, not writing. A note that restates someone else's thinking without a stance of my own is reference too, or a candidate for deletion when the source says it better. And a note that duplicates another—same claim, same shape—gets merged. Two notes that share an idea but express it differently are not duplicates; I keep both.

**Draft** means the material is captured but the piece is not yet mine. A note stays here if it surveys a topic instead of making one claim, reads the same under any byline, takes its shape from a quotation it explicates, or ends by summarizing. To leave `draft`, decide what the piece claims and why the claim is mine to make.

**Develop** means the claim is owned and the argument is under construction. The note has one thesis, my voice, and paragraphs that advance the case. But something is still open: a step asserted instead of earned, a fact unchecked, an ending that does not land.

**Review** means only editorial work remains. The piece opens, turns, and lands; removing any paragraph would cost something; every fact and quotation has been checked; and the title and description describe the text as it now stands. I would let it go out today if I had to.

Much of what I publish teaches instead of arguing, and the ladder reads the same for an explainer with two words swapped: "claim" becomes what the reader should come to understand, and "argument" becomes the order that builds that understanding.

### Getting on and up the ladder

Every capture lands in an inbox folder, and routing it out means setting properties. Each note gets a `kind`, the property that says what sort of note it is—reference, writing, journal, and a few more; a writing note bound for the byline also gets a rung, usually `draft`, and a rating. When I am torn, I rate low. An under-rated note costs a re-read later, and an over-rated one puts unfinished work in the queue.

The work between rungs is editing, and each ladder note carries a `needs` property: one line on what it needs next. At `draft` that is the claim to decide, at `develop` the step to earn or the fact to verify, at `review` the date to take. I rewrite the line when the work is done or the note moves up. The editing is a Claude Code skill that copy edits in my voice and, on non-fiction, adds an editor's notes on the idea, the structure, the facts, and the ending. Each change goes in only when I approve it.

A push across many notes runs from a list in a note of its own: a goal such as "two in review on every site," the notes picked for it with their state, and the date each one moved. When the goal is met, the list is archived.

## Strength: how good a note is

`status` says how finished a note is. It cannot say how good it is, and the two come apart all the time. A polished note can be slight, and the best idea in the vault can be three rough paragraphs. So a second property, `strength`, rates the piece from 1 to 4:

- A 4 is best work: a claim that is mine to make, defended in a way a reader could not rebuild from the sources. If I had to show a stranger one piece, this is a candidate.
- A 3 is solid: one claim, honestly defended, with nothing I would take back. Most finished work belongs here.
- A 2 is real but slight: defensible but small, or already widely held. A reader finishes it unchanged.
- A 1 is weak: the argument does not hold, or a stronger note covers the same ground. The answer is not line editing; it is a rewrite from the claim up, a merge, or retirement.

There is no middle rung, so every rated note lands above or below the middle.

`strength` rates a piece at its **best plausible form**, not as it stands. That is a deliberate break from the ladder's rule. For readiness, only the page counts. For worth, the question is what the claim can carry once the work is done. A published note has no gap between the two, since its text is final. A draft does, and that gap is what the property is for: `strength: 4` with `status: draft` is the best work not yet finished.

One pattern earned its own rule. A lot of my writing takes a quoted statement and works on it—pressing on its terms, testing it, rescuing it. Done well, that reliably makes a 3 and rarely a 4, so an explication tops out at 3 unless my own claim clearly exceeds the source's. Excellence inside someone else's frame is not the same as owning the ground.

Poems and fiction take the same four rungs, read as craft and effect. I don't judge recipes, reading lists, data tables, or quotations published without commentary as writing at all, so they get `strength: 0`.

## Zero and empty are different answers

`0` means the scale does not apply. A missing `strength` means I have not rated the note yet. Those are different answers, and the difference matters in Bases, where both `0` and a missing value count as false in a filter. A filter written `!strength` to mean "not yet rated" also catches every recipe in the vault. The filter that means what it says is `!strength && strength != 0`.

I first marked notes outside the scale with the string `X`, which kept them apart from empty values. But it made the property hold both numbers and a string, so a filter like `strength >= 3` no longer worked, and every comparison fell back to equality. A plain integer from 0 to 4 keeps the magnitude comparisons, at the price of that one careful filter. If you add a rating property, pick its type first and declare it in Obsidian's property types, so the values never drift.

## What a full rating pass showed

I expected `status` and `strength` to be independent. They were not. When I first rated every writing note blind to its rung, in the summer of 2026, drafts averaged 2.56, develop notes 3.30, and review notes 3.67. Promotion tracks quality, which is what a working ladder should do.

The second property still earns its place. A rung does not tell me the worth: `draft` spans 1 through 4. Crossing the two properties finds the notes that matter. Thirty-eight notes sat at `strength: 4` in `develop`—strong pieces partly built—and no view could tell them apart from the rest of that rung before. And every published post has the same `status`, so `strength` is the only way to ask which posts to point a reader at and which to revise or retire.

The pairing I predicted would matter most hardly existed. Only two notes were rated 4 and still at `draft`. Strong claims rarely sit rough; the backlog is one rung up.

## One base runs it

A single `.base` file reads these properties back as work queues, and most of its views show `needs` beside the title, so choosing what to work on means reading a column. The view I open first, Next to finish, lists draft and develop notes rated 3 or 4, strongest first: the best work not yet published. Others list the notes still unrated, using the careful filter; the posts dated in the next four weeks; and published posts rated 1 or 2, to revise, merge, or retire. One kanban per site runs left to right through the rungs.

## Slots and order

Each site has its own publishing days, and a site and a date together make a slot. No two notes may hold the same future slot, whatever their rung, and a check warns me when one of a site's days in the next four weeks is open. A post dated in the future goes live on its day through a scheduled rebuild of the site, so I can queue weeks ahead and publish nothing by hand on the day.

Links set some of the order. A post may not link to a post that goes live after it, so when one piece's prose leans on another, the one it leans on goes first. A link that sits only in a closing "See also" line sets no order: if its target is not scheduled at all, the link degrades to plain text and the post can go out first. If the target is scheduled later, the publish still refuses, so I date the target first or hold the link back.

Some sites run a planned order of their own, where each post follows the one before it on a reading path. A note can end with a `Next:` line pointing the reader to the following post, and the publish checks that its target is still live.

## A nightly check

A check runs every night before the vault's daily commit. It fails on a note whose frontmatter breaks the rules above—a published note without a `date`, a `slug` not in URL form, two notes holding one slot—warns about open publishing days, and holds published prose to the house style.

## What to borrow

You need none of my tooling to use the design. Give your writing two properties instead of one: how finished it is, and how good it could be. The interesting notes are the ones where those disagree.
