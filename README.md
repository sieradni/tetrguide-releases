# tetrguide

Analyze TETR.IO screenshots locally: load a screenshot of your game, let
TSV read the board, next queue, hold and active piece, then
rank the best next placements or search for setup sequences with visual plans.
No account is needed, and your screenshots stay on your PC.

This release is version `0.10.0`, for Windows (64-bit) and for Macs with
Apple Silicon. On Windows it comes as a desktop installer
(`tetrguide-<version>-win-x64-setup.exe`) or a portable zip
(`tetrguide-<version>-win-x64.zip`); on a Mac it is a disk image
(`tetrguide-<version>-macos-arm64.dmg`). Each includes its own Python runtime,
vision part, search engine and built web page, so you do not need to install
Python, Node.js or a browser extension.

## Start here (Mac)

You need a Mac with Apple Silicon and macOS 14 or later. This is the first Mac
release: it was built and checked on GitHub's Macs, so please report anything
that looks wrong.

1. **Download** the `.dmg` from the official releases page:
   <https://github.com/sieradni/tetrguide-releases/releases/latest>.
2. Open it and drag **tetrguide** to **Applications**, then open the app.
3. **macOS blocks the first start**, because the app is not signed by Apple yet.
   If you downloaded it from the page above, open **System Settings > Privacy &
   Security**, scroll down and choose **Open Anyway**.
4. **To update**, download the new `.dmg` and replace the app. The app tells you
   when a newer version is out.

The **Using the app** section below applies to the Mac too. The other sections
are about Windows.

## Start here (Windows)

1. **Download** the installer (recommended) or the zip from the official
   releases page:
   <https://github.com/sieradni/tetrguide-releases/releases/latest>.
2. **Installer:** run `tetrguide-<version>-win-x64-setup.exe`. It installs for
   your user only (no administrator prompt), adds a Start Menu shortcut and
   starts the desktop app. The app opens its own window. It runs its local
   server on port 8000 when that port is free, and picks another free local
   port when port 8000 is busy, so another program does not stop the app. The
   window always uses the same app address, so its update notice and
   browser-stored settings stay across restarts. Clicking the app again
   brings the open window forward instead of starting a second copy.
   **Portable zip:** extract the whole zip first (right-click, **Extract All...**),
   open the extracted `tetrguide-<version>` folder and double-click `start.bat`.
   Keep the black console window open while you use it. The page opens in your
   browser at <http://localhost:8000/>.
3. On the **Screenshot** tab, drop a PNG or JPEG screenshot onto the page, use
   **Choose screenshot**, or paste one with Ctrl+V, then click **Parse board**.
   Fix anything the vision reader was unsure about in the review bar or on the
   board, then click **Rank next placements** or **Find setup sequences** on
   the **Position & rank** tab. The default settings work out of the box;
   player profiles are optional.

The first start can take a few seconds while Windows scans the new files.
Later starts are usually quicker.

## Requirements

- Windows 10 or 11 (64-bit). The installer needs the Microsoft Edge WebView2
  Runtime; if it is missing, the installer downloads and installs it. The
  portable zip uses your current browser (Edge, Chrome or Firefox).
- About 1.5 GB of free disk space (the zip is about 300 MB; the extracted
  folder or installed app is about 1 GB, plus any optional vision updates).
- **Microsoft Visual C++ 2015-2022 Redistributable (x64)** if it is not
  already installed. Screenshot parsing uses native libraries that need it.
  The app still starts without it, but **Parse board** reports that vision is
  unavailable. Download it from Microsoft:
  <https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist>
  (choose the x64 redistributable), then restart the app.

## First-run notes

- **Windows may warn you.** This build is not code-signed yet, so Microsoft
  Defender SmartScreen may say "Windows protected your PC". If you downloaded
  the installer or zip from the official releases page, choose **More info**
  and then **Run anyway**. Do not disable your security software.
- Security software may scan the newly installed or extracted files, so the
  first start can be slow. If your organization blocks unsigned programs or
  restricts app execution, the app may not start on a managed PC; ask your IT
  team rather than bypassing policy.
- The app runs a local server at `127.0.0.1` and listens only on this PC.
  Your screenshots are not uploaded. Network access is used only for the
  automatic update checks when the app starts, the manual **Check for vision
  update** / **Check for app update** buttons, and **Install update** (GitHub).
- **Installer data folders:** the installer keeps logs, vision updates,
  search runs and the app window's local page data under
  `%LOCALAPPDATA%\com.tetrguide.analyzer\`. Vision updates install there, so
  the installed app folder can stay read-only.
- The portable zip keeps vision updates under its own `vision\` folder; keep
  that folder writable.

## Using the app

- **Screenshot tab:** load an image and click **Parse board**. The review bar
  and editable board let you correct anything the vision reader was unsure
  about. You can also decode a fumen or blueprint link in **Decode a link**
  without a screenshot.
- **Position & rank tab:** choose a player style if you want a different
  search style, or keep the defaults. **Rank next placements** scores the next
  move; **Find setup sequences** searches further ahead and takes longer.
  **Stop** cancels a running search.
- **Stopping:** in the installed app, close the app window. If a search is
  running, the app asks before cancelling it and closing. In the portable zip,
  close the black console window or press Ctrl+C in it. Closing the browser
  tab alone leaves the local server running.

### Options

Open Command Prompt in the extracted folder (for example, type `cmd` in the
folder's address bar and press Enter), then run:

    start.bat --port 8123
    start.bat --no-open

`--port` listens on another port (open <http://localhost:8123/> in that case)
and `--no-open` does not open the browser automatically. If port 8000 is
already in use, stop the other copy or choose another port.

## Updating

- **App (installer):** the app checks for a newer release automatically when
  it starts. When an update is available, a prominent banner at the top of the
  page names the new version; click its **Install update** button. You can also
  click **Check for app update** in the App update box at any time. The app
  downloads the official installer, checks its size and SHA-256, closes itself,
  runs the installer and starts the new version. Your data and settings stay in
  place. If the in-app update cannot start, the button changes to **Open
  download page** and opens the official GitHub release download in your
  browser; you can also download the installer from the releases page and run
  it yourself. Updates never install without your click.
- **App (portable zip):** the same banner names a newer version and offers the
  download. Download the new zip, close the app, extract the new release and
  replace the folder with the new one. Use the same port so the browser keeps
  its storage for this app.
- **Vision part:** the app also checks the vision part automatically when it
  starts. Click **Install** in the Vision part box when a newer part is
  available; it goes into the writable vision folder and is used on the next
  screenshot. You can also click **Check for vision update** at any time.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| A black window flashes and disappears, or nothing happens | Extract the *whole* zip first, then run `start.bat` from the extracted folder. To see the error text, open Command Prompt in that folder and run `start.bat` there. |
| "Windows protected your PC" | The build is unsigned. If you downloaded it from the official releases page, choose **More info** then **Run anyway**. Otherwise close it and download again from the official page. |
| The window says port 8000 is already in use | The installed app normally picks another free port by itself. This message means `TETRGUIDE_PORT` pinned a busy port or startup failed: close the other copy of the app, or unset or change `TETRGUIDE_PORT`. For the portable zip run `start.bat --port 8123` and open <http://localhost:8123/>. |
| **Parse board** fails, or the page says vision is unavailable | Install the Microsoft Visual C++ 2015-2022 Redistributable (x64) from the link above, then close and restart `start.bat`. If Windows Security protected or quarantined a file, restore it only when you are sure the zip came from the official release page. |
| The page does not open | Keep the console window open and open <http://localhost:8000/> manually. Check the console for an error. |
| A vision update fails to install | Move the folder to a normal user folder that you can write to (not Program Files or a read-only location), then try again. |
| Files seem to be missing or the page cannot be found | Delete the extracted folder, extract the whole zip again (right-click, then **Extract All...**), and start `start.bat` from the new folder. |

If you report a problem, include any error text shown in the app or console
window, your Windows version and the build version from the page header.

## What is in this folder

- `start.bat` and `start.sh`: launchers (use `start.bat` on Windows).
- `python\`: bundled Python runtime and packages.
- `vision\`: the TSV part (`tsv\<version>\`).
- `engines\`, `backend\`, `frontend\`, `data\`: search engine, API, built
  page and value models.
- `docs\CHANGELOG.md`: release notes for this and earlier versions.
- `LICENSE`, `NOTICE`, `THIRD_PARTY_NOTICES.md`: licenses and attributions.
- `VERSION`: the build version shown in the page header.

This list describes the Windows package.
