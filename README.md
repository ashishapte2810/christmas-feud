# Christmas Feud (GitHub Pages version)

One file: `index.html`. No build step, no accounts for players, no API keys.

## Put it online (about 3 minutes)

1. Sign in to GitHub with a personal account and create a **new public repository** (for example `christmas-feud`).
2. On the new repo page, choose **uploading an existing file**, drag in `index.html`, and click **Commit changes**.
3. Open **Settings, then Pages**. Under Source choose **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute, your game is live at `https://YOUR-USERNAME.github.io/christmas-feud/`.

## On the night

1. **Laptop:** open your game link. This is the TV board. Cast this tab to the TV and click the page once to turn on sound.
2. **Host:** click **Open host panel in a new tab** on the board (or scan the "Host phone" code with your own phone). Keep the host panel off the TV.
3. **Teams:** one person per team scans their team's QR code with their phone. Phones must be on the **same Wi-Fi** as the laptop.
4. Press **Enter** in the host panel to start. Keys: **A/B** who buzzed, **1 to 8** reveal an answer, **X** strike or wrong, **Enter** start or next round, **U** undo.

## No phones, or the connection server is blocked

If the board says "Can't reach the connection server", the network is blocking the free PeerJS service. The game still runs fully from one laptop: open the board tab and the host tab in the **same browser**, tap **No phones? Run the buzzers myself**, and call who buzzed first. This mode works without internet.

## Adding questions

Host panel, then Questions, then New question. Type the question, tap **Copy a prompt for Claude**, paste it into claude.ai, then paste Claude's reply into the box and tap **Use the pasted answers**. Edit anything, then save. Your questions and game progress are saved in the browser you used for the host panel, so use the same browser on the night.

## Dry run checklist (5 minutes)

- Board opens and shows two QR codes.
- Host panel top-right shows the **TV** chip green.
- Each phone scans in and the board shows a green dot for that team.
- A buzz from one phone locks out the other and the TV flashes the winner.
