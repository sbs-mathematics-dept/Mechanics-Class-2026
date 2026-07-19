# Mechanics 9709 · Paper 4 — Flipped-Classroom Tool

A browser-based flipped-classroom tool for A-Level Mechanics (Cambridge 9709, Paper 4).
It spins for a random presenter and a random end-of-chapter question, reveals the answer and the full
worked solution, and keeps a shared gradebook across all three quarters.

Everything runs in the browser — **no login, no server, works offline**.

## What's in this folder

| File | What it is |
|------|-----------|
| `index.html` | Front page — links to the three quarter tools |
| `quarter1.html` | Q1 · Chapters 1–3 (Exercises 1–3, 51 questions) |
| `quarter2.html` | Q2 · Chapters 4–5 (Exercises 4–5, 29 questions) |
| `quarter3.html` | Q3 · Chapters 6–9 (Exercises 6–9, 48 questions) |

Keep all four files together and hosted at the **same web address** — that is what lets the three
quarters share one gradebook.

---

## Part A — Put it online with GitHub Pages (free)

You only do this once. It gives you a link like
`https://YOURNAME.github.io/mechanics/` that opens on any device.

1. **Make a GitHub account** (skip if you have one): go to https://github.com and sign up (free).
2. **Create a repository:** click the **+** (top right) → **New repository**.
   - Repository name: `mechanics`
   - Set it to **Public** (only the *tool* is public — never your grades; see Part C).
   - Tick **Add a README file** is optional; leave the rest as default → **Create repository**.
3. **Upload the files:** on the repo page click **Add file → Upload files**.
   - Drag in **all four files**: `index.html`, `quarter1.html`, `quarter2.html`, `quarter3.html`
     (and this `README.md` if you like).
   - Scroll down → **Commit changes**.
4. **Turn on Pages:** go to **Settings** (top of the repo) → **Pages** (left menu).
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)** → **Save**.
5. **Wait ~1 minute, then get your link.** Refresh the Pages settings page; it shows
   *"Your site is live at https://YOURNAME.github.io/mechanics/"*.
   Open that link — you'll see the front page. Bookmark it on your laptop and phone.

To update anything later, repeat step 3 (Upload files) with the new version; Pages refreshes automatically.

---

## Part B — Using it in class

1. Open your Pages link and pick the quarter.
2. **First time only:** go to **Setup** and type your 16 real student names. They are remembered in that
   browser and shared with all three quarters.
3. Each session: **Spin student + question** → the student presents → **Reveal answer** →
   **Reveal full solution** → **Mark presented** → **Score presenter** (rubric).
4. The **Gradebook** tab shows every student's Q1/Q2/Q3 scores and their term average with an A*–U band.

---

## Part C — Saving grades so they follow you anywhere

Grades are stored in the browser's local storage. That is per-device, so use the built-in backup to
move them around. **This keeps grades private and out of GitHub.**

- **Back up:** in any quarter, go to **Setup → Export backup (.json)** and save the file to your
  **Google Drive / OneDrive / Dropbox**. Do this at the end of each grading session.
- **Restore / move to another device:** open the tool on the other device → **Setup → Import** →
  choose the `.json` file from your Drive. All names and grades load in.
- **Tip:** always keep the classroom laptop as your "master" and export after each session. The `.json`
  file is small and holds names, all grades, and each quarter's presented list.

### Moving your existing grades onto the hosted version
If you already entered grades in the **local files** (opened from your computer), those live under a
different address than the hosted site, so they won't appear automatically. One-time fix:
open the local file → **Setup → Export backup** → open the hosted link → **Setup → Import**.

---

## Privacy note

- The **app** is fine to host publicly — it contains no student data.
- **Never** commit or upload your grade `.json` backups to a public GitHub repo. Keep them in your
  private Drive/OneDrive only.
- If your school requires grades to stay inside its systems, keep the backups in your school Google/OneDrive account.

---

## Credits

Questions and worked solutions © Cambridge University Press 2017,
*Cambridge International AS & A Level Mathematics: Mechanics* (Coursebook).
Tool built for classroom use.
