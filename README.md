# Lab Bench Live

A live classroom quiz: you show questions on the projector, students join on their phones with a 6-digit PIN, answers and scores appear instantly.

- **Free hosting:** GitHub Pages serves the app; Google Firebase (Cloud Firestore) carries the live answers.
- **Question types:** Quiz, Multi-select, True/False, Type answer, Slider, Puzzle (ordering), Poll, Word cloud, Open-ended, Info slide.
- **Media:** paste (Ctrl+V), drag or upload images; YouTube links with start/stop times; direct video or image links.
- **Equations:** wrap LaTeX in dollar signs, e.g. `$v = u + at$`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (teacher and student sides) |
| `firebase-config.js` | Where you paste your Firebase keys |
| `firestore.rules` | Security rules to paste into Firebase |

## Try it first (no accounts needed)

Double-click `index.html`. It opens in **demo mode**: click *Teacher? Create and host quizzes* → *Add sample quiz* → *Host live*, then open the join link in other tabs of the same browser to play as students. Demo mode only works on one computer; the steps below make it live.

## Step 1 — Put the app on GitHub Pages (about 10 minutes)

1. Create a free account at <https://github.com>.
2. Click **+** (top right) → **New repository**. Name it `quiz`, choose **Public**, click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, `firebase-config.js` and `firestore.rules`, then **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, and **Save**.
5. After a minute or two your app is at `https://YOUR-USERNAME.github.io/quiz/`. This is the address students use.

## Step 2 — Connect Firebase (about 15 minutes)

1. Go to <https://console.firebase.google.com>, sign in with a Google account and click **Create a project**. Any name; Google Analytics can be switched off.
2. **Database:** in the left menu choose **Build → Firestore Database → Create database**. Pick location **europe-west2 (London)** and **Start in production mode**.
3. **Rules:** open the **Rules** tab, delete what is there, paste the whole contents of `firestore.rules`, click **Publish**.
4. **Sign-in:** choose **Build → Authentication → Get started**. Under *Sign-in method* enable **Google** (and **Email/Password** if you want it as a backup). Then open **Settings → Authorised domains → Add domain** and add `YOUR-USERNAME.github.io`.
5. **Keys:** click the gear icon → **Project settings**. Under *Your apps* click the web icon **`</>`**, give it a nickname, **Register app**. Copy the values shown in `firebaseConfig`.
6. On GitHub open `firebase-config.js`, click the pencil icon, paste each value between its quotes, and **Commit changes**.

Wait a minute, reload your GitHub Pages address, and the yellow demo-mode banner disappears. Firebase menu names change occasionally; if a label differs, look for the nearest match.

## Running a quiz

1. Open your address and click **Teacher? Create and host quizzes** (or add `#host` to the address). Sign in.
2. **New quiz** → add questions → **Host live**. The lobby shows the address, PIN and a QR code.
3. Students open the address (or scan the QR code), enter the PIN and a name.
4. **Start**. Each question ends when everyone has answered or time runs out; **Next** moves on. Faster correct answers earn more points (1000 down to 500; double-points questions 2000 down to 1000).
5. At the end, download the results as a CSV (opens in Excel), then **Close game**.

If your browser crashes mid-game, reopen the teacher page: it offers to resume the game with scores intact.

## Limits to know about

- **Free allowance:** Firestore's free plan allows 50,000 reads and 20,000 writes per day. Each student uses roughly 8–10 reads and 1 write per question, so about 250 students can play a 20-question quiz in one day (for example, ten classes of 25). Beyond that the game stops working until the next day unless you switch the Firebase project to the pay-as-you-go plan.
- **Videos:** video *files* cannot be uploaded, because Firebase's file storage is no longer on the free plan. Upload your clip to YouTube (unlisted is fine) and paste the link. Videos play on the projector only.
- **Images** are shrunk automatically to about 1400 px so they fit in the database.
- **Who can host:** anyone who signs in can create their own quizzes in your project. To restrict hosting to yourself, see the comment at the top of `firestore.rules`.
- **Not included yet:** images as answer options, Kahoot's "drop pin" and "brainstorm" types, team mode, music.

## Backups

On the quiz list, **Export** saves a quiz (with its images) as a `.quiz.json` file; **Import quiz file** loads it back or shares it with a colleague.
