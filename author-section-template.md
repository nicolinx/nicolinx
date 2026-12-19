# Author section template

A short `## Author` block to paste into the README of a repo. Not used by GitHub itself. Pick the version that matches what the repo is for, fill the placeholders, delete the rest.

Every version has the same parts, in this order: who you are, what you offer (optional), and where to find you. Who you are and the links line are the same everywhere. What you offer changes with the goal of the repo.

## Step 1: pick the goal

| The repo is for | Reader | Use |
|---|---|---|
| Finding freelance clients | Founders, product owners | Freelance versions F1 to F4 |
| Getting hired full-time or on contract | Recruiters, hiring managers, contractors | Hiring versions H1 to H3 |

If a repo serves both, pick the main goal. Two pitches in one block read as unsure.

## Where to put it

- Near the bottom, under `## Author`, after License and Contributing (and Credits, if the README has one).
- Not at the top. A reader who opens a repo came for the code. They see the block after they know whether the repo is useful.
- One block per README. Do not repeat the same link elsewhere in the same file.

## Shared parts

### Who you are

```md
Built by [Nicodemus Lin](https://github.com/nicolinx), a senior Flutter engineer.
```

For a repo that is not Flutter (Kotlin, Swift, and so on), use "a senior mobile engineer". See the rules at the end.

### The links line

Last line of every version, after a blank line:

```md
[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

- Website points to the home page, not to `/freelance`. A freelance link, when there is one, sits in the pitch above it.
- Do not add the GitHub link here. It is already on the name.
- Do not add more links. Two is enough.

---

## Freelance versions

### F1: general

```md
## Author

Built by [Nicodemus Lin](https://github.com/nicolinx), a senior Flutter engineer.
I take freelance Flutter work: new apps, existing apps, and moves from native to Flutter.
[See what I take on](https://www.nicolin.dev/freelance) or [email me](mailto:nicolin.work@gmail.com).

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

### F2: starter kit or template repo

Use when the repo is something people build on. Replace the second sentence with what they are likely to need next.

```md
## Author

Built by [Nicodemus Lin](https://github.com/nicolinx), a senior Flutter engineer.
If you want help setting this up for your own app, or reviewing an app that already uses it, [see how I work with clients](https://www.nicolin.dev/freelance).

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

### F3: app or demo repo

Use when the repo shows a finished app. Point to the case study first, then to the freelance page.

```md
## Author

Built by [Nicodemus Lin](https://github.com/nicolinx), a senior Flutter engineer.
[Read the case study](https://www.nicolin.dev/projects/<slug>). I take freelance Flutter work, [details here](https://www.nicolin.dev/freelance).

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

Replace `<slug>` with a real project slug from nicolin.dev, or delete the case study sentence. Without it, the second line reads: `I take freelance Flutter work, [details here](https://www.nicolin.dev/freelance).`

### F4: tooling or plugin repo

Use when the readers are developers who may not need a contractor. Keep the pitch to one line.

```md
## Author

Made by [Nicodemus Lin](https://github.com/nicolinx). I also take [freelance Flutter work](https://www.nicolin.dev/freelance).

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

---

## Hiring versions

For repos that are part of a CV: a portfolio app, a learning project, a code sample. The reader is deciding whether to talk to you, so there is no sales line. The links are the call to action.

### H1: identity only (default)

Use unless there is a reason to say more. It does not go stale.

```md
## Author

Built by [Nicodemus Lin](https://github.com/nicolinx), a senior mobile engineer.

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

### H2: open to roles

Use only while you are actively looking. Remove it when you stop. A stale "open to roles" line does more harm than none.

```md
## Author

Built by [Nicodemus Lin](https://github.com/nicolinx), a senior mobile engineer, open to full-time mobile roles.

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

### H3: open to full-time or contract

Use when contract work is also fine with you. Say "contract", not "freelance", so a recruiter reads it as a role and not as a service.

```md
## Author

Built by [Nicodemus Lin](https://github.com/nicolinx), a senior mobile engineer, open to full-time and contract mobile roles.

[Website](https://nicolin.dev) · [LinkedIn](https://www.linkedin.com/in/nicodemus-lin/)
```

---

## Rules for filling it in

- Keep the claim to what is true on the site. Do not add numbers here that nicolin.dev does not show.
- No em dashes, no filler words. Write it the way the rest of the README reads.
- Test the links after pasting. Every link in the block must open a real page.
- Change nothing in the block when you copy it between repos, except the placeholders and the Flutter swap below.
- Flutter swap: in a repo that is not Flutter (Kotlin, Swift, and so on), write "a senior mobile engineer" and "freelance mobile work" in place of "a senior Flutter engineer" and "freelance Flutter work". Keep the Flutter wording in Flutter repos. Only use the mobile wording if nicolin.dev/freelance says mobile, not only Flutter. The hiring versions already use "mobile" and need no swap.
- Do not mix: a freelance sentence in a hiring repo tells a recruiter you are selling, not applying.
- Review the block when your situation changes (hired, or no longer looking). Update every repo that uses H2 or H3.

## Used in

| Repo | Version | Why |
|---|---|---|
| `shelf-android-compose` | H1 | Learning project in Kotlin, part of the CV |
