# Taking Over TeachOrange — A Guide for the Non-Technical Owner

This guide is for whoever now looks after **[teachorange.com](https://www.teachorange.com)**
and is not a programmer. It assumes no technical background. You will not be writing
code — you will be *asking for* code, from an assistant called Claude Code, and then
checking that you got what you asked for.

That is a real skill, and it is mostly the skill you already have: **describing what
you want precisely, and noticing when the result isn't it.**

> If you are a developer, read [technical-reference.md](technical-reference.md) instead.

---

## 1. What the website actually is

Strip away the jargon and there are four things.

| | What it is | Where it lives |
|---|---|---|
| **The content** | The activities, their descriptions, tags, and the files attached to them | A database on a rented computer |
| **The code** | Instructions for turning that content into web pages | Text files, stored on GitHub |
| **The server** | A rented computer, always on, that runs the code | A company called Hostinger |
| **The pipeline** | An automatic process that moves new code onto the server | Runs on GitHub |

The crucial split: **content and code are separate things, changed in completely
different ways.**

- Adding an activity, editing a description, uploading a handout — that is **content**.
  You do it yourself, through a web form, and it is live immediately. No programmer,
  no Claude.
- Changing how the page *looks*, adding a new page, changing who can see what — that
  is **code**. That is what this guide covers.

Think of it as a journal. Content is the articles. Code is the typesetting, the
layout, the rules about what appears where. You can accept a new article without
redesigning the journal.

### Changing content — you already can do this

Go to **[teachorange.com/admin/](https://www.teachorange.com/admin/)** and sign in
with your staff account. You can add and edit activities, categories, tags, and
upload files. Changes appear on the site immediately.

**Nothing in the rest of this guide is needed for ordinary content work.** If all you
want is to add activities, you are already done.

---

## 2. The vocabulary you actually need

Six words. You will see them constantly; everything else you can ask about as it comes up.

| Word | What it means | A familiar comparison |
|---|---|---|
| **Repository** (or "repo") | The complete collection of code files, plus every version there has ever been | A manuscript with perfect track-changes history, going back to the first draft |
| **Branch** | A private working copy where changes are made safely | A copy of the manuscript you mark up without touching the submitted version |
| **Commit** | One saved change, with a note explaining why | A dated revision with a margin note |
| **Pull request** (or "PR") | A proposal: "here are my changes, please review" | Submitting revisions to an editor |
| **Merge** | Accepting the proposal into the real version | The editor accepting the revision |
| **Deploy** | Putting the accepted version onto the live website | The issue going to print |

The one sentence that matters:

> **Nothing you do affects the live website until a pull request is merged.**

Until that moment, you are working on a copy. You can experiment freely. This is the
safety net, and it is a real one.

---

## 3. One-time setup

You need three things. Ask whoever is handing the site over to you to sit with you
for this part — it is twenty minutes once, and then never again.

1. **A GitHub account**, added to the `SU-OSPO` organisation with write access to
   `engaged-learning-resources`
2. **Claude Code installed** on your computer
3. **A copy of the website's code** on your computer

For step 3, once Claude Code is running, you can simply ask:

> Clone the repository `SU-OSPO/engaged-learning-resources` into my Projects folder,
> then set it up so I can run the website on my own computer. Walk me through
> anything you need from me, one step at a time.

Claude will handle the rest and tell you if something is missing. The project needs
Python and PostgreSQL installed; Claude can check for those and tell you what to do.

### Running the site on your own computer

Before changing anything, it helps to see the site running privately, where mistakes
cost nothing:

> Start the TeachOrange website on my computer so I can look at it in my browser,
> and give me the address to open.

You will get a web address like `http://localhost:8000`. That is the site running on
your own machine, visible only to you. **Changes you make here do not affect the real
website.** This is where you should try everything first.

---

## 4. Five rules

These are the whole safety system. Everything else is recoverable.

**1. Never work directly on `main`.**
`main` is the real website. Always ask Claude to make a branch first. If you forget,
ask: *"Am I on a branch, or on main?"*

**2. Always look before you merge.**
A pull request shows exactly what changed, in red and green. You do not have to
understand the code — but you should see that it changed *roughly what you expected*,
in roughly the places you expected. Three files when you asked for one wording fix is
worth a question.

**3. Ask Claude to explain anything you don't understand.**
It is not a bother and it is not a stupid question. *"Explain what this change does in
plain English"* is a perfectly good prompt, and you should use it often.

**4. If something feels wrong, stop and ask rather than pressing on.**
Undoing one change is easy. Undoing six changes layered on a misunderstanding is not.

**5. Never paste passwords, API keys, or login details into the chat.**
If a task seems to need one, say so and ask for another way. There almost always is one.

---

## 5. How to ask Claude for things

A good request has four parts. You do not need all four every time, but the more you
give, the less back-and-forth.

| Part | Example |
|---|---|
| **What** you want | "Add a Frequently Asked Questions page" |
| **Where** it should appear | "linked in the top menu, next to Contact" |
| **What it should contain** | "three questions to start with, I'll send the text" |
| **How** you'll know it worked | "show it to me running on my computer first" |

Put together:

> Add a Frequently Asked Questions page to the TeachOrange site, linked in the top
> menu next to Contact. Use the same visual style as the Consulting page. Put three
> placeholder questions in for now. Make the change on a new branch, then show it to
> me running on my computer so I can look before anything goes live.

That last sentence — *make it on a branch, show me first* — is worth adding to almost
every request.

### Three prompts worth memorising

- **"Explain this to me in plain English."** After any change.
- **"Show me what this looks like before anything goes live."**
- **"What else does this affect?"** Catches the knock-on consequences you can't see.

---

## 6. Recipe book

Copy these, change the specifics.

### Change wording on a page

> On the TeachOrange home page, change the heading from "Engaged Teaching Activities
> for Instructors" to "Teaching Activities for Every Classroom". Make the change on a
> new branch and show me the result on my computer first.

*How to check:* look at the page on your computer. The heading should read correctly,
and nothing else on the page should have moved.

### Add a new page

> Add a new page to the TeachOrange site at the web address /resources/. Give it the
> same look as the Consulting page, with a heading, an introduction, and three
> sections I can fill in later. Link it in the top menu. New branch, and show me
> before anything goes live.

*How to check:* visit the address on your own computer. Confirm the menu link works
and the page matches the rest of the site.

### Change who can see something

> At the moment anyone can browse activities without an account, and only the file
> downloads require signing in. I want activity detail pages to require signing in as
> well. Explain what that would change for visitors before you do it, then make the
> change on a new branch.

*How to check:* ask Claude to confirm the automatic tests still pass. Access rules are
one of the places where a small change has large consequences — asking for the
explanation first is not optional here.

### Understand how something works

> Explain how the search on the Browse Activities page works. What exactly does it
> look at when someone types a word? Plain English, no code.

This changes nothing. Use it freely — it is the fastest way to learn the site.

### Find where something lives

> Where in the code is the text that appears on the Contact page? Just tell me the
> file, don't change anything.

### Fix something that looks wrong

> On the Browse Activities page, the filter sidebar overlaps the cards when I make my
> browser window narrow. Reproduce it, explain what's causing it, then fix it on a new
> branch and show me.

*How to check:* make your browser window narrow yourself and look.

### Put a change live

> The FAQ page looks right. Open a pull request for it, and summarise what changed in
> plain English so I can review it before merging.

---

## 7. How a change reaches the website

Five steps. Claude does 1–3; you do 4; the machinery does 5.

```mermaid
flowchart TD
    A["1 · Claude makes a branch<br/><i>a private working copy</i>"] --> B["2 · Claude makes the change"]
    B --> C["3 · Claude opens a pull request<br/><i>the proposal</i>"]
    C --> D["4 · YOU review and merge<br/><i>the only step that is yours</i>"]
    D --> E["5 · Automatic checks run,<br/>then the site updates itself"]
    E --> F([Live on teachorange.com<br/>~3 minutes])
```

**Step 4 is the only one where you decide anything**, and it is the only step that
affects the real website. Before merging, ask:

> Summarise this pull request in plain English. What changed, and what could it
> possibly break?

### The automatic safety check

When you merge, a set of **47 automatic tests** runs first. These check that the
important things still work — people can register, the pages load, the search
returns results. **If any test fails, the website is not updated.** The broken change
simply does not go out.

And if the site somehow fails to respond after an update, the system **puts the
previous version back by itself**.

Two honest caveats:

- The tests cover behaviour, not appearance. A page can pass every test and still
  look wrong. That is why you look at changes on your own computer first.
- The automatic undo restores the *code*, not the *database*. If a change altered
  how information is stored, undoing it needs a person. Claude will tell you when a
  change touches the database — if it says "migration", that is what it means, and
  that is a moment to go slowly.

---

## 8. When something goes wrong

**The website is down or showing errors.** This is the one genuine emergency.

> The TeachOrange website is not loading. Check whether the server is running, look at
> the error logs, and tell me what you find in plain English before changing anything.

The most likely cause is known and written down: the program that runs the website is
not automatically restarted if it stops. Claude can restart it. This is listed as the
top outstanding fix in [operations.md](operations.md#known-gaps).

**A change made things worse.**

> The last change caused a problem. Undo it and put the website back to how it was
> before, then explain what went wrong.

**Emails aren't arriving.** Already diagnosed, and the cause is not a bug you can fix
by changing code. Password-reset emails land in people's **junk folders**, because
they are sent in a way that mail providers find suspicious. The fix needs access to
the domain settings at GoDaddy, which nobody on the project currently has. The exact
steps are written down in [operations.md](operations.md#email) — hand that section to
whoever controls the domain.

> ⚠️ **Do not let anyone "fix" this by changing the sender address** without doing the
> domain setup first. That change makes delivery *worse*, not better — the reasons are
> in the same document.

---

## 9. When to stop and get a person

Claude is capable, but some things carry consequences that no amount of care in the
chat window will catch. Get human help for:

- Anything involving **money, contracts, or the domain name**
- **Giving someone access** to the server, the code, or the admin
- Changes to **who can see student or instructor data**
- Anything you were asked to do by an email you didn't expect
- A change you've attempted three times that still isn't right — something is being
  misunderstood, and a fourth attempt will not fix it

The Syracuse University Open Source Program Office (**ospo@syr.edu**) maintains this
repository and is the right first contact.

---

## 10. A worked example

What it actually looks like to change something.

**You want to add a sentence to the Consulting page.**

> On the TeachOrange Consulting page, add a sentence at the end of the "For
> Instructors" section saying: "Consultations typically run 45 minutes and can be in
> person or over Zoom." Make the change on a new branch and show me the page on my
> computer.

Claude makes a branch, edits the page, starts the site locally, gives you an address.

**You look at it.** The sentence is there. The rest of the page is unchanged.

> That looks right. Open a pull request and tell me in plain English what changed.

Claude opens the pull request and reports: one file changed, one sentence added, no
tests affected.

**You read it, then merge.** The automatic checks run. About three minutes later the
sentence is on the real website.

Start to finish: perhaps five minutes, and at no point did you need to know what the
code looked like.

---

## 11. Where everything is written down

| Document | What it's for |
|---|---|
| **This guide** | Running the site without a technical background |
| [technical-reference.md](technical-reference.md) | The full technical picture — hand to a developer |
| [operations.md](operations.md) | The server, deploys, what to do when things break |
| [development.md](development.md) | Setting up a programmer's working environment |
| [configuration.md](configuration.md) | Settings and what they control |
| [er_diagram.md](er_diagram.md) | How information is organised in the database |

And the things known to need attention are listed in one place:
[operations.md → Known gaps](operations.md#known-gaps). Worth reading once, so that
nothing on the list is a surprise later.

---

## Glossary

| Term | Plain meaning |
|---|---|
| **Admin** | The web form at `/admin/` where you add and edit activities |
| **Branch** | A private working copy of the code |
| **Commit** | One saved change with a note |
| **Database** | Where the activities, accounts and tags are stored |
| **Deploy** | Updating the live website with new code |
| **Django** | The toolkit the website is built with |
| **GitHub** | Where the code and its history live |
| **Localhost** | The site running privately on your own computer |
| **Merge** | Accepting a proposed change |
| **Migration** | A change to how information is stored. Go slowly — these are the hardest to undo |
| **Pull request** | A proposed change, ready for review |
| **Repository** | The code and its complete history |
| **Server** | The always-on rented computer running the website |
| **Test** | An automatic check that something still works |
