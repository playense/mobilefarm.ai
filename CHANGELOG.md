# What's new in MobileFarm AI

Get the app at [mobilefarm.ai](https://www.mobilefarm.ai/) (free account). The app shows an **Update** button when a new version is out.

## 0.4.4 · December 29, 2026

**Phones**
- A phone's picture pauses when nobody is looking, so a view left open can't run its battery down: when the window has been hidden for a minute, a phone's large view after 10 minutes without mouse or keyboard, and the grid after 30. Move the pointer and it comes back. A phone a bot or another program is using keeps going.
- Battery alerts say what was going on: whether the phone said it was charging, whether its screen was on and whether a large view was open, and for how long.
- A phone's actions stay open while you move the pointer onto them, in the dashboard and beside a phone's own window.

## 0.4.3 · December 29, 2026

**Computers**
- A computer opens in a window of its own, shaped like its screen, like Screen Sharing. Its toolbar has full screen, files, keep on top and a resolution menu (Native, 1440p, 1080p, 720p or a custom size).
- Sharper and faster: on a PC the screen is captured and encoded by the graphics card (30 frames a second at full size for very little CPU), and on a Mac by a small built-in helper. The picture keeps up on slower connections by lowering its quality instead of lagging.
- The computer's pointer is drawn by your viewer, so it moves without delay. While you control the computer, your own pointer takes its shape.
- File transfer: switch on **Allow File Transfer** in the app's menu on that computer to browse its files, upload, download, rename and delete. Drop files on its screen to send them to its Downloads folder. Agents can use files on computers too (`list_files`, `pull_file`, `push_file`).
- Add a computer from **What are you adding?** with step-by-step setup. The computer you're using shows as **This Mac** or **This PC**.
- Changing the screen's shape reshapes its window (no black bars).

**Phones**
- A phone shows as **In use** when another program drives it through adb, such as a script or an AI agent running in a terminal.
- A phone's actions show only while the pointer is on the phone, so the phone gets more room. In its own window they float beside the window.
- A phone's own window keeps the phone's shape as you resize it, with no empty space beside it.
- Each phone or computer reopens its window where you left it, at the same size.
- Opening a phone or computer shows its picture at once.
- **Log** shows a phone's own log (Android logcat or the iPhone system log). Agents can read it with `read_log`.

**Chat**
- Closing the chat slides it away smoothly.
- The bot panel's close button works again in the app.

## 0.4.2 · December 28, 2026

**Your Macs and PCs as devices**
- Show a computer's screen in MobileFarm: switch on **Share This Mac's Screen** (or **This PC's**) in the app's menu on that computer. It's off until you switch it on there, and it can't be switched on from anywhere else. On a Mac it asks for the Screen Recording permission once.
- Control it from another computer: switch on **Allow Control** in the same menu (a Mac asks for the Accessibility permission). Click, drag, scroll and type in its large view. ⌘ and Ctrl swap between Mac and PC so shortcuts work, ⌘V / Ctrl+V types your clipboard there, and pressing Esc twice gives the keyboard back.
- A bar at the top of the controlled computer shows who is controlling it, with a **Stop** button.
- Agents can work on your computers too. Computers are numbered from 901: mention one in a chat (for example @901) or tick it, and MF or MF Pro operates it with the mouse and keyboard. "All phones" never includes computers. MCP apps get `list_computers`, `click`, `scroll`, `drag`, `move_mouse` and `press_keys`.

**New layout**
- The Phones tab is now **Devices**, with a new icon.
- A chat opens as a panel beside the chat list. The large phone stays on the right, and both can be open at once.
- Search and **+** (new chat or new bot) sit at the top of the chat list, and the search box has a filter (All, Unread, Bots).
- A search window (⌘K) jumps to any chat, bot or device.
- The top bar moves the window when you drag it. The window buttons sit closer to the corner.
- Switching chats no longer makes the panels flicker or replay their animations.

## 0.4.1 · December 28, 2026

**Sign-in**
- Signed up or signed in on mobilefarm.ai and downloaded the app there? The app now signs you in by itself the first time it opens: your browser opens for a moment, confirms it is you, and the app is ready. You can close that browser tab.

## 0.4.0 · December 27, 2026

**AI agents (MCP)**
- New `list_files` and `pull_file` tools: an agent can look through a phone's files and copy one off it. Pictures come back as images it can see, text files as text, other files (videos, PDFs, APKs) as a file up to 20 MB. On the local address, `save_to` saves the file straight to your computer, up to 2 GB.
- `push_file` can fetch a file from another of your computers on the same network (for example, a build on your Mac sent to a phone plugged into your PC).

**Phones**
- Battery warnings only come for phones added to your account, and no longer count the charge a phone used while it was unplugged.

## 0.3.9 · December 24, 2026

**New layout**
- The agent chat is always open in a column on the left, the phones are in the middle and the large phone is on the right, with its actions in a list beside it.
- Make the phones smaller or bigger with the zoom bar at the bottom of the phone list (it shows when the pointer is over the list), or Ctrl/⌘ + scroll.

**Sign-in**
- You stay signed in: a sign-in now lasts a year and renews itself each day you use MobileFarm (it ended after 14 days).
- The sign-in window is never blank when the app starts before the internet is up: it loads the page again by itself.

**Windows**
- File Manager shows the folders and files on Android phones (it showed empty folders).

**File Manager**
- Size and date line up in their columns again, and a picture's preview fits its panel.

## 0.3.8 · December 18, 2026

**Phones**
- New **Keep dark** in Actions (and Batch tools): an Android phone's own screen stays off while it streams, and you still see and control it in the app. It saves most of the power a phone uses, so phones that are always plugged in stop running flat. The computer remembers it for each phone and keeps the screen dark after restarts.
- Your computer now tells MobileFarm when a plugged-in phone keeps losing charge, so you're warned before it runs out and switches off.

**Windows**
- Start at Login works again after updating from an early Windows version (it pointed at the app's old folder).

## 0.3.7 · December 13, 2026

**Windows**
- MobileFarm AI runs on Windows 10 and 11 (64-bit) with Android phones. iPhones and iPads connect to a Mac, and show up on your PC too.

**Phones**
- Pasting from your computer (⌘V or Ctrl+V) works on Android 6 and older. Those phones have no Paste key, so the text is typed in, and it is on the phone's clipboard too.
- iPhones on iOS 27 show Asleep when their screen is off, and Wake turns the screen back on.
- Wake never gets stuck on "Waking": if a phone doesn't answer within 15 seconds, it says so and you can try again.
- A plugged-in Android phone that doesn't show up is picked up by itself: the app restarts its connection to the phones (up to 3 times).

## 0.3.6 · December 5, 2026

**Phones**
- A phone's orientation lock shows the same on every computer: change it from one dashboard, or on the phone itself, and every other open dashboard updates its Orientation icon and menu within a few seconds.

## 0.3.5 · December 4, 2026

**Phones**
- Orientation lock tells you when a phone refuses it, instead of saying it's locked. OPPO, realme and OnePlus phones block the change until Settings → Developer options → Disable permission monitoring is on (on Xiaomi: USB debugging (Security settings)), and the message says so.
- On Android 9 and older, the lock turns ordinary apps, but home screens and apps that only allow portrait stay upright.

**Downloads**
- The Mac app now downloads from GitHub Releases, which is faster.

## 0.3.4 · December 4, 2026

**Phones**
- Orientation lock now holds on every screen, including home screens and apps that only allow portrait. Before, the lock could be set but those screens stayed upright.
- The Orientation button's icon turns with the phone, and its menu ticks the current setting. The old Rotate button is gone: Orientation does the job.

## 0.3.3 · December 4, 2026

**Phones**
- New Orientation lock under Actions: keep an Android phone in Portrait, Landscape, Portrait upside down or Landscape flipped no matter how it's held, or switch Auto-rotate back on. With Sync on, it applies to every selected phone. While a phone is locked, Android's floating rotate button is hidden.

## 0.3.2 · December 1, 2026

**New look**
- A new logo: two overlapping phones. The app icon shows it on a dark tile, and the menu bar icon matches.

**Phones**
- Phones turned sideways keep an upright tile in the grid, with the picture across the middle. The large phone view has a full-screen button.
- No more green flicker on iPhones after rotating: half-drawn frames are skipped.

**AI agents (MCP)**
- New `push_file` tool: an agent can send a photo, video, document or .apk to a phone, from a web address, from the file's contents, or from a file on this Mac. Android photos and videos show up in the gallery; on iPhone, files land in Files → On My iPhone → MobileFarm.

## 0.3.1 · November 29, 2026

**iPhones with iOS 26 or older**
- If an iPhone still ignores taps after its control helper restarts, MobileFarm AI signs and installs a fresh copy by itself. Previously you had to plug the phone into another Mac to fix it.
- The control helper restarts at most once every 5 minutes, so the picture no longer restarts on every tap while a phone is stuck.

**Macs**
- Adding a Mac that's already a host, for example to move it to another account, no longer takes it offline.
- The add-iPhone window names this Mac, or says when this Mac isn't hosting phones.

## 0.3.0 · November 28, 2026

**iPhones with iOS 26 or older**
- Taps recover by themselves: if an iPhone stops responding to touches while its screen still streams, the app restarts its control helper. You no longer need to unplug the phone.
- Old taps are dropped: a tap stuck behind a slow one is skipped, so it can't land somewhere unexpected seconds later.
- No more green screens: the iPhone video helper skips the empty frames an iPhone sometimes sends, which showed as a solid green screen.

## 0.2.9 · November 28, 2026

**iPhone files**
- The **File Manager** now works on iPhones, with two folders:
  - **MobileFarm**: send files from your Mac to the iPhone. They appear on the phone in **Files → On My iPhone → MobileFarm**, where they can be opened, shared or saved to Photos. You can also make folders, download and delete here.
  - **Photos**: the photos and videos taken on the iPhone. Copy them to your Mac with one click. HEIC photos preview right in the app. Read only, as iOS allows.
- iPhones already set up are signed again once, by themselves, to add the MobileFarm folder.

## 0.2.8 · November 28, 2026

**MacBooks**
- New: **Stay awake with the lid closed**, in **Settings → General → App** and the menu bar menu, on MacBooks that are hosts. Close the lid and the phones stay online. It's off by default, and macOS asks for your Mac password to turn it on or off.
- It turns itself off when you switch it off, quit MobileFarm AI, or remove this Mac as a host. A MacBook that stays awake closed can get warm, so keep it on a desk and plugged in.

## 0.2.7 · November 28, 2026

**Updates**
- The **Update** button now shows what's new before you download, with a **Download** button.
- **Settings → General → App** shows your version and whether you're up to date, with **Check for updates**.
- **Keep this Mac awake** is now in **Settings → General → App** too, on Macs that are hosts. It's on by default and keeps the Mac from sleeping while its phones are connected, so they stay online.

**Phones**
- Phones turned sideways keep a thin frame and normal corners in the grid, and fill the side panel's width.
- A phone that an MCP app (like Cursor or Claude) or another Mac's AI command-line tool is using now shows **In use** with the app's name. Agents wait until it's free.

**AI agents**
- More reliable connections when an AI command-line tool on one Mac drives phones on another Mac on the same Wi-Fi.

## 0.2.6 · November 28, 2026

**iPhone screens**
- Smoother, sharper iPhone streams, especially on Intel Macs. Large screens are scaled to a size the Mac can encode in real time, so frame rates stay up.
- No more flicker or frozen frames on iPhones. A fresh full frame is sent at least every 2 seconds and right away when a viewer needs one.
- A phone's tile no longer turns solid green while an AI agent is working on it.
- The Mac catches up instantly when a viewer falls behind, instead of showing a broken picture.

**AI agents**
- Phone locking: while one agent is using a phone, no other agent can take it over. The tile shows who is using it.
- AI command-line tools (Claude Code, Codex, Gemini CLI, Grok Build, Cursor CLI) installed on one Mac can drive phones plugged into another Mac on the same Wi-Fi. On the Cloud plan they also work from anywhere.
- Command-line tools are marked **This Mac only**, so everyone in the workspace can see which Mac a tool belongs to. Agents connected with an API key work from any Mac.

**Updates**
- An **Update** button appears in the sidebar the moment a new version is published, and only then.

**iPhone setup**
- Signing with an App Store Connect API key now works on every Mac (fixes "could not set bundle id in plist").
