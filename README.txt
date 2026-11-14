RIFF HUNTER 1.0.0
==================

Riff Hunter is an installable web app, set up like Dust Hunter and Habit Hunter.
It runs from a free GitHub Pages site, installs on a phone, tablet or laptop,
and works offline once it's installed.

Put it online (about 10 minutes, once)
--------------------------------------
1. Sign in at github.com and create a new PUBLIC repository called riff-hunter.
2. Upload everything in this folder: index.html, manifest.webmanifest, sw.js,
   README.txt, and the fonts and icons folders. Keep the folders as they are.
   (On the repository page: Add file > Upload files, then drag the files and
   both folders in, then Commit changes.)
3. Go to Settings > Pages. Under "Build and deployment", set Source to
   "Deploy from a branch", choose the main branch and the / (root) folder, then Save.
4. After a minute or two your link appears at the top of that page, for example:
   https://<your-username>.github.io/riff-hunter/

The code is public, but your progress isn't: it lives on each device, and in a
private Gist only if you turn on sharing.

Install it
----------
- Android: open the link in Chrome, tap the three-dot menu, then Install app.
- iPhone or iPad: open the link in Safari, tap Share, then Add to Home Screen.
- Laptop: open the link in Chrome or Edge and click the install icon at the
  right of the address bar.

Bring your progress across from the Claude version
--------------------------------------------------
1. In the Claude version, open Settings and tap Copy backup.
2. In the installed app, open Settings, tap Paste a backup, paste, then tap Load backup.
3. Your progress is saved under the name you gave it. Tap your name at the top
   right at any time to switch players.

Your son's own player
---------------------
- Same device: tap your name at the top right, type his name under "Add a player",
  then tap Add. Each player has their own stage, lessons, tests, tempos and songs.
- His own device: first turn on sharing (below), then send him the setup link.
  When he opens it, Riff Hunter asks "Who's playing?" and he adds himself.

Share between devices (optional)
--------------------------------
Sharing uses a private GitHub Gist, the same way Dust Hunter does.
1. Make a GitHub access key: github.com > Settings > Developer settings >
   Personal access tokens > Tokens (classic) > Generate new token (classic).
   Tick only the "gist" box. You can reuse the key you made for Dust Hunter.
2. In Riff Hunter on your main device: Settings > paste the key > Create shared data.
3. Tap "Send setup link to another device" and open that link on each other device.
The link contains your access key. Send it only to family, privately.

Updating to a new version
-------------------------
Upload the new files over the old ones in the same repository. Each device picks up
the new version the next time it opens the app while online (sometimes it takes a
second open). Progress is never touched by an update.

Backups
-------
Settings > Save to a file (or Copy backup) saves every player's progress. Load it back
with Load a file or Paste a backup. Loading merges; it never deletes anything.
