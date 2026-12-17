# NLP QUEST — Global Arcade Leaderboard

This package preserves the original retro quiz (Assignment 1: 13 questions, 20 marks) and adds an online ranked mode. The game still works offline in Practice mode. No database service is required: **all persistent ranked data is in `leaderboard.json` in your GitHub repository**, written by a Cloudflare Worker.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Arcade website, player profile, timer, ranked and practice modes, leaderboard. |
| `questions.json` | Server-side source of questions and answer key. It matches the question bank embedded in the HTML. |
| `leaderboard.json` | Empty initial data file. The Worker updates the copy in the data branch. |
| `worker.js` | Cloudflare Worker (JavaScript module) for read, start and finish APIs. |
| `README.md` | This setup guide. |
| `tests/worker.test.mjs` | Optional local tests using a simulated GitHub API; Node.js 22+ required only for these tests. |

## 1. Upload to GitHub

1. Open your existing quiz repository (or create a new public repository such as `NLP-Quest`).
2. Upload `index.html`, `questions.json`, `leaderboard.json`, `worker.js`, and `README.md` to the root of your website branch (usually `main`). You can also upload the optional tests directory.
3. Go to **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save. If your original site is already deployed this way, leave the settings unchanged.
4. In the repository's branch selector, create a branch named **`leaderboard`** from `main`. This branch will contain the initial `leaderboard.json`. Keeping score commits on a separate branch avoids rebuilding the website for every score submission. Do not merge or reset this branch during normal website updates.

Example website URL: `https://YOUR-USERNAME.github.io/NLP-Quest/`. The origin for the Worker is only `https://YOUR-USERNAME.github.io` (no repo path or trailing slash).

## 2. Create a GitHub fine-grained token

1. Go to https://github.com/settings/personal-access-tokens/new (sign in first).
2. Name it `NLP Quest leaderboard`, choose an expiry date, and select the repository owner as the resource owner.
3. Under repository access, select **Only select repositories**, and select your quiz repository only.
4. Under repository permissions, set **Contents: Read and write**. Metadata read access is automatically included. No other permissions are needed for this app.
5. Generate the token and keep it temporarily in a secure place. The token has repository write permission, not just permission for one file: use a dedicated repository, and never commit it to GitHub, paste it into HTML, or send it in a chat.

If the repository belongs to an organization, token approval may be needed. If the token expires or is revoked, replace it in the Worker secret; no website code changes are required.

## 3. Create the Cloudflare Worker

1. Open https://dash.cloudflare.com/ and sign in/create an account.
2. Open **Workers & Pages**, create a Worker application (the Hello World/starter option is fine), and deploy it. Name it something like `nlp-quest-leaderboard`.
3. Open your new Worker, select **Edit code** (or the equivalent code editor), replace all starter code with the complete contents of `worker.js`, and deploy. This is an ES-module Worker; no npm packages or external database are needed.
4. Go to the Worker's **Settings → Variables and Secrets**. Add these values, replacing the examples with your own repository details:

| Name | Type | Example value |
| --- | --- | --- |
| `GITHUB_OWNER` | Text | `your-github-username` |
| `GITHUB_REPO` | Text | `NLP-Quest` |
| `SITE_ORIGIN` | Text | `https://your-github-username.github.io` |
| `SITE_BRANCH` | Text | `main` |
| `DATA_BRANCH` | Text | `leaderboard` |
| `GITHUB_TOKEN` | **Secret** | your fine-grained token from step 2 |

Save/deploy the changes. The exact Cloudflare dashboard labels may change. If you use a custom domain, set SITE_ORIGIN to its actual HTTPS origin. Copy the Worker's public HTTPS URL, for example `https://nlp-quest-leaderboard.your-subdomain.workers.dev`.

5. Open the Worker URL in your browser. It should return `{"ok":true,"service":"NLP Quest leaderboard","storage":"GitHub JSON"}`. This checks configuration, not GitHub access. Next open `YOUR-WORKER-URL/leaderboard?level=a1` and confirm it returns a JSON object with `maxScore:20` and `rows:[]` on a new board. This checks both GitHub files and read permissions.

## 4. Connect the website

Open `index.html` in your GitHub `main` branch and find this line:

```js
const LEADERBOARD_API = 'PASTE_WORKER_URL_HERE';
```

Replace just the placeholder, using the public Worker URL from step 3, e.g.:

```js
const LEADERBOARD_API = 'https://nlp-quest-leaderboard.your-subdomain.workers.dev';
```

**This is only a URL; it is not the GitHub token.** Commit the edited HTML to `main`. Wait for the Pages deployment to finish, then reload the website.

## 5. Test your live setup

- Open the website. The Hall of Fame should say there are no scores yet, rather than an error.
- Enter a nickname and enable **RANKED PLAY**. Start Assignment 1. Complete the quiz and check that the results say `SCORE SAVED TO GITHUB` and display the official server time.
- Open the GitHub repo, switch to the `leaderboard` branch, and open `leaderboard.json`. You should see one player and one completed run. The `main` copy stays unchanged by design.
- Play again and submit a lower score: tries and clears should increase, but the best score and best time should not worsen.
- Start a run, return to the menu and start a replacement: the previous run counts as an attempt but not a clear.
- Use a different browser/private window with a different nickname and verify that the global ranking appears on both browsers. Use practice mode to verify no new leaderboard commit is created.

The table refreshes on entering the menu, on manual Refresh, and approximately every 45 seconds while the menu is visible. A result is uploaded immediately on completion; a failed upload is queued on that browser and can be retried with Sync pending in the menu.

## How ranking works

- **Tries** = successfully registered ranked starts, including unfinished and abandoned runs.
- **Clears** = submitted ranked runs; skipped questions count as zero. A perfect run is a separate counter.
- **Score** = highest weighted marks across submitted runs, calculated by the Worker from question IDs and original answer indices, not a client-supplied score.
- **Best time** = fastest server-measured time among runs at the player's best score. Higher score beats lower score, even if slower. Equal scores rank by lower elapsed time; exact ties use nickname ordering.
- **Play time** = sum of elapsed times for submitted runs, not abandoned runs. **Last played** = latest start or finish in the selected level/version.
- Practice mode and mistake-only retries do not affect the leaderboard. With only Assignment 1 available, Start All Levels uses the same ranked board as Assignment 1.
- Ranked time includes time spent on the menu, offline pauses, and network delays until the Worker receives the finish request. A ranked run expires after 24 hours. If the first successful finish is delayed by a connection problem, its official time is longer; if the Worker saved the result but its response was lost, a duplicate finish returns the original time and score without double counting.

## Future Assignments 2 and 3

Update both the embedded `BANK` in `index.html` and `questions.json` on the **site branch**. The lists must match exactly; each question needs a globally unique ID, prompt, options, zero-based correct index, marks, number, topic, and explanation. Keep the configured Worker URL intact. Do not overwrite the existing `leaderboard.json` in the data branch. You do **not** need to redeploy the Worker for ordinary question-bank updates. The Worker calculates a version hash of each level's question text, choices, marks and answers, so old runs remain in GitHub but don't mix with changed versions. Updating Assignment 2 alone leaves Assignment 1's version unchanged. An active ranked run from a changed version can no longer be submitted; finish existing ranked runs before publishing a changed bank.

Assignment 1 Q13 still uses the likely intended correction (`A is false but R is true`), because the official answer was not provided. If your teacher confirms a different answer, update both question banks; the affected level's leaderboard will start a new version.

## Security, privacy and limits

- The GitHub token is a Cloudflare secret. The browser gets only the public Worker URL. The Worker writes only `leaderboard.json` on the configured data branch.
- A high-entropy browser player key prevents casual overwrite of another player's nickname/results; only its SHA-256 hash is stored in GitHub. Nicknames are case-insensitively unique and fixed once registered. Clearing site data or changing devices loses the key; choose another nickname if necessary. There is no password recovery, verified school identity, or cross-device login. Use one tab per ranked player.
- The repository is public. Nicknames, opaque player IDs, hashed player keys, scores, run timestamps, and Git history are publicly visible. Do not use real names or other personal information unless willing to make them public; removing records from the current JSON does not remove earlier Git history.
- The Worker checks answer validity, computes scores and times, prevents duplicate starts/finishes for a run ID, and uses GitHub blob SHAs with conflict retries. It also rate-limits starts per player (2 seconds). CORS restricts other browser origins, but isn't authentication against scripts. A public practice bank exposes correct answers, and scripted clients can cheat or create new player identities. This is a casual class leaderboard, not a secure exam platform. Stronger abuse protection would require additional authentication/rate limiting.
- GitHub and Cloudflare free-tier/rate limits apply. Every ranked start and finish creates a Git commit; this is best for a small class, not high traffic. The file is capped at 850 KB to stay below GitHub's 1 MB base64 content threshold. If it becomes full, archive old runs and deliberately reset or migrate the board. Do not upload the empty starter JSON over live data. Token expiry, rate limits, branch protection or network failures may temporarily stop submissions. Practice still works.
- The Worker does not require persistent Cloudflare storage. Do not protect the data branch in a way that prevents your token from writing to it. Do not place secrets in your public repository.

## Optional tests

With Node.js 22+ installed, from this folder run:

```bash
node tests/worker.test.mjs
```

The test uses an in-memory GitHub mock; it does not use your real account or network. It covers weighted scoring, server times, retries, duplicate requests, ownership checks, nickname collisions, version isolation and ranking updates. The UI was also exercised in Chromium using mocked API, storage and crypto because direct browser navigation was blocked in the test environment. Live Cloudflare/GitHub deployment has not been tested with your credentials; step 5 is required.

Official documentation:
- GitHub contents API: https://docs.github.com/en/rest/repos/contents
- Cloudflare dashboard deployment: https://developers.cloudflare.com/workers/get-started/dashboard/
- Cloudflare secrets: https://developers.cloudflare.com/workers/configuration/secrets/
- Worker limits: https://developers.cloudflare.com/workers/platform/limits/
