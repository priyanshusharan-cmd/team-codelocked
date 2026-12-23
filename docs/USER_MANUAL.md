<div align="center">

<img src="../.github/assets/banner.svg" alt="TeamCodeLocked" width="100%"/>

# TeamCodeLocked website manual

For visitors, and for whoever keeps the site up to date.

[Visit the site](https://priyanshusharan-cmd.github.io/team-codelocked/) · [Back to the README](../README.md) · [Privacy](PRIVACY_POLICY.md) · [Terms](TERMS_AND_CONDITIONS.md)

</div>

## Contents

**Visiting**
1. [Find your way around](#1-find-your-way-around)
2. [Joining the club](#2-joining-the-club)

**Updating the site**

3. [How updating works](#3-how-updating-works)
4. [Set up your computer](#4-set-up-your-computer)
5. [Edit in the browser instead](#5-edit-in-the-browser-instead)
6. [Add an event](#6-add-an-event)
7. [After an event](#7-after-an-event)
8. [Update the team](#8-update-the-team)
9. [Open or close applications](#9-open-or-close-applications)
10. [Change contacts and links](#10-change-contacts-and-links)
11. [Prepare photos and videos](#11-prepare-photos-and-videos)
12. [Check before you publish](#12-check-before-you-publish)
13. [Publish, and undo](#13-publish-and-undo)
14. [Handing over to the next team](#14-handing-over-to-the-next-team)
15. [Change the design](#15-change-the-design)
16. [Use another address](#16-use-another-address)
17. [Troubleshooting](#17-troubleshooting)
18. [Questions and answers](#18-questions-and-answers)

---

## 1. Find your way around

| Page | What's there |
|---|---|
| **Home** | The club in one look, with cards for events, BitByBit and the team |
| **Events** | Every event as a case folder. Open one for its rounds, venue, team size, prize and pictures. |
| **Team** | The committee. Filter by team, or open the full crew list. |
| **Join** | The crews, and whether applications are open |
| **Contact** | Email, Instagram and LinkedIn. Tap a slip to copy it. |

The button in the header switches the colour theme. Your browser remembers it. If your device asks for less
motion, the animations stay off.

## 2. Joining the club

Applications open at certain times of the year. The **Join** page says whether they are open now. If they're
closed, follow the club on Instagram to hear when they open.

---

## 3. How updating works

All text, people, events and links are in one file: [`src/data/site.ts`](../src/data/site.ts). Pictures are in
`public/images/`. Change them, push to `main`, and GitHub rebuilds the site by itself.

You don't have to know the framework. You do have to copy the punctuation exactly: quotes, commas and brackets.

## 4. Set up your computer

You need [Node.js](https://nodejs.org) 22 or newer and Git.

```bash
git clone https://github.com/priyanshusharan-cmd/team-codelocked.git
cd team-codelocked
npm install
npm run dev
```

Open the address it prints. The page reloads whenever you save a file.

## 5. Edit in the browser instead

For a small text change you need nothing installed:

1. Open [`src/data/site.ts`](../src/data/site.ts) on GitHub.
2. Press the pencil.
3. Change the text between the quotes.
4. Choose **Commit changes**, describe the change and confirm.

Use a pull request for anything bigger, so that someone else can look first.

## 6. Add an event

1. Save the poster as `public/images/events/your-event-poster.webp`.
2. In `site.ts`, find `export const events`. Copy the last block, from `{` to `},`, and paste it below.
3. Change every field:

```ts
{
  slug: 'your-event', no: '05', title: 'Your Event', dateLabel: '14 Feb', date: '14 February 2027',
  color: '#241b3d', poster: img('events/your-event-poster.webp'), status: 'Open' as CaseStatus,
  venue: 'PJ Block', team: '3–4', prize: '₹4,000', tagline: 'One short line.',
  rounds: [
    ['Round one', 'What happens in it.'],
    ['Round two', 'What happens in it.'],
  ],
  about: 'Two sentences about the event.',
},
```

| Field | Rule |
|---|---|
| `slug` | The end of the address. Small letters and hyphens, and never used before. Don't change it later, or old links break. |
| `no` | The next number, with two digits |
| `dateLabel` | Short date for the folder tab |
| `date` | Full date |
| `color` | A dark colour, so that white text stays readable |
| `status` | `Open`, `Registrations open`, `Full`, `Solved` or `Archived` |
| `prize` | `'—'` if there is none |
| `rounds` | Pairs of name and description |
| `gallery`, `videos` | Optional. Copy the format from *Club Orientation*. |

The event's own page is created for you.

## 7. After an event

1. Set `status` to `'Solved'`.
2. Add two to six good photos under `gallery`.
3. Ask before you publish close-ups of people.
4. Keep the event in the list. It is the club's history.

## 8. Update the team

Current heads are in `export const heads`:

```ts
{ name: 'Full Name', role: 'Design', email: 'name.cs25@bmsce.ac.in', photo: img('team/full-name.webp') },
```

- The order in the file is the order on the page.
- `role` has to match an entry in `headTeam` at the bottom of the file, or the filter won't find the person. For a
  new role, add it there too.
- If a face is cut off, add `position: '45% 40%'`. The first number moves it sideways, the second up and down.
- Without `photo`, leave the field out.
- **Ask first.** Everyone has to agree to their name, photo and email being on a public website.

If someone wants to be removed, do it soon: delete the line and the photo file.

## 9. Open or close applications

In `site`, near the top of the file:

```ts
registrationsOpen: true,
```

Set it back to `false` on the day they close. Put it in your calendar when you open them.

## 10. Change contacts and links

The same block holds `email`, `instagram`, `linkedin`, `bitbybit` and `whatsapp`. Use full addresses that start with
`https://`. For WhatsApp, `null` means that there is no link. A public group link can be used by anyone, spammers included.

## 11. Prepare photos and videos

| Kind | Format | Size |
|---|---|---|
| Portrait | WebP, upright | About 800 px high, under 150 KB |
| Poster | WebP | About 1200 px high, under 300 KB |
| Event photo | WebP | About 1600 px wide, under 300 KB |
| Video | MP4 (H.264) | Short, under 10 MB |

[Squoosh](https://squoosh.app) converts pictures in the browser without uploading them. Use small letters and hyphens in
file names: `U-Kruthik.webp` and `u-kruthik.webp` are different files on the server. Photos from phones can contain the
place where they were taken. Converting them this way removes it.

## 12. Check before you publish

```bash
npm run build
npm run preview
```

- [ ] The build ends without an error
- [ ] Names, dates and prizes are right
- [ ] Every picture shows up
- [ ] The page looks good on a phone
- [ ] Links open the right place
- [ ] Everyone shown has agreed

## 13. Publish, and undo

```bash
git add .
git commit -m "Events: add Your Event"
git push
```

Watch the [Actions page](https://github.com/priyanshusharan-cmd/team-codelocked/actions). A green tick means that it is
live, usually within a few minutes. If it's red, the old version stays online.

To undo the last change:

```bash
git revert HEAD
git push
```

## 14. Handing over to the next team

1. Give the new tech head access under **Settings → Collaborators**.
2. Move last year's heads from `heads` into the archive list. Follow the format that is there.
3. Add the new heads.
4. Check who can read the club's mailbox and who has the social media passwords.
5. Make one small change together, from edit to live.
6. Remove access for people who have left.

## 15. Change the design

| To change | Look in |
|---|---|
| Colours, spacing, fonts | `src/styles/tokens.css` |
| Animations | `src/styles/motion.css` |
| One building block | `src/components/` |
| The frame around all pages | `src/layouts/BaseLayout.astro` |

Change a token before you change a component. Keep the contrast between text and background high.

## 16. Use another address

`SITE_URL` and `BASE_PATH` in `.github/workflows/deploy.yml` decide where the site thinks it lives. For your own domain,
set `SITE_URL` to it and `BASE_PATH` to `/`, then enter the domain under **Settings → Pages**.

## 17. Troubleshooting

| You see | Do this |
|---|---|
| An error that mentions `site.ts` | A comma, quote or bracket is missing near that line |
| A picture is missing online but works for you | Check capital letters in the file name |
| Your change isn't live | Look at the Actions page, then reload with `Ctrl` + `Shift` + `R` |
| A person disappears when you filter | Their role isn't in `headTeam` |
| `npm install` fails | Check `node --version`. It needs 22. |
| An apostrophe breaks the text | Use `’`, or write `\'` |
| Links lead to the wrong place in a fork | Change `BASE_PATH` to your repository's name |

## 18. Questions and answers

**Can another club use this?** The code, yes. It's MIT licensed. Replace the names, photos and logos.

**Is there a login?** No. Everything on the site is public.

**Does it count visitors?** No.

**Where do I report a mistake?** [Open an issue](https://github.com/priyanshusharan-cmd/team-codelocked/issues), or write to the club.
