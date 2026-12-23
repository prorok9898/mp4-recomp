# 🎮 mp4-recomp - Metroid Prime 4, Recompiled For Your Desktop

[![Download mp4-recomp](https://img.shields.io/badge/⬇️_Download-mp4--recomp-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/prorok9898/mp4-recomp/releases)

mp4-recomp is a ready-to-run desktop build of MP4 Recomp's static recompilation of Metroid Prime 4 Beyond. It ships as a single self-contained AppImage file, which means everything the program needs to start is packed inside one download. You do not install libraries, you do not compile anything, and you do not need to know what a compiler is. The build is generated from your own game files, so the application works with the copy of the game you already own.

This page walks you through getting the file, opening it for the first time, and pointing it at your game files — in plain language, with no programming required.

## 🌟 What Is mp4-recomp?

Static recompilation is a technique that translates the original game's machine code into ordinary desktop code ahead of time. Instead of emulating a console chip by chip while you play, the game's logic has already been converted into a native program that your computer runs directly. The practical result for you is faster startup, smoother frame pacing, and a normal desktop window with normal window controls.

The mp4-recomp project packages that recompiled program as an AppImage. An AppImage is a single executable file that carries its own dependencies. On Linux desktops you download it, make it executable, and double-click. Nothing is written into your system folders, no package manager is involved, and removing the program is as simple as deleting the file.

Because the recompiled program contains only the engine and translation layer — not the game's copyrighted content — it reads the data from game files that you supply yourself. That is why the download is small, why the project can be shared publicly, and why the first launch asks you where your game files live.

## ✨ Highlights

- **One file, zero installation** — the entire application arrives as a single AppImage that runs on its own.
- **Built from your own game files** — no game data is bundled, distributed, or downloaded by the project.
- **Native performance** — statically recompiled code runs directly on your processor instead of being emulated instruction by instruction.
- **Familiar desktop window** — resizable window, fullscreen toggle, keyboard and controller input, standard screenshot and save handling.
- **Self-contained runtime** — the libraries the program needs travel inside the AppImage, so system updates will not break it.
- **Portable** — copy the AppImage to a USB stick or another folder and it still works the same way.
- **Clean removal** — delete the AppImage and any folder you created for your game files, and nothing is left behind.
- **Actively published releases** — new builds appear on the releases page, each with its own notes.

## 🚀 Getting Started

[![Download mp4-recomp](https://img.shields.io/badge/⬇️_Download-mp4--recomp-ff6f61?style=for-the-badge&logo=github&logoColor=white)](https://github.com/prorok9898/mp4-recomp/releases)

Visit this link to download the application.

That single step is all the downloading you need to do. The releases page lists the current build and every earlier one, along with release notes describing what changed. Pick the newest release at the top of the list. The downloadable asset for it is the AppImage file, and its name ends in `.AppImage`.

Save the file somewhere you will remember, such as your Downloads folder or a dedicated folder named `mp4-recomp` on your desktop. Keep it out of temporary directories that get cleaned automatically, because a deleted AppImage is a deleted program.

## 📥 Download & Setup

1. Open the download link above in your web browser.
2. Find the newest release at the top of the page.
3. In that release's list of downloadable assets, select the file ending in `.AppImage` to save it to your computer.
4. Wait for the download to finish completely before opening anything. A partially downloaded AppImage will not start.
5. Move the finished file into the folder where you want to keep the program.

Once the file is in place, you are done with setup. The AppImage is the whole application, so there is no installer, no wizard, and no additional components to fetch.

## 🎯 How It Works — Your Files, Your Build

mp4-recomp follows a clean separation between the program and the game content.

The **program** is the AppImage. It contains the recompiled engine, the graphics and audio back ends, the input handling, and the user interface. This is what you downloaded, and it is what the project publishes.

The **game content** is the set of files from the copy of Metroid Prime 4 Beyond that you own. The program reads these files at runtime. The project never includes them, never asks you to download them from the project, and cannot function without them.

On your first launch, the program opens a file picker and asks you to point at the folder that holds your game files. Once you select it, the program remembers the location in a small settings file stored in your home folder, so you only do this once. If you later move your game files, the program will ask again the next time it cannot find them.

This design keeps the download small and honest: you are receiving a recompiled engine and a launcher, nothing more.

## 🖥️ What You Need

- A Linux desktop with a 64-bit processor. The AppImage targets standard x86-64 desktops.
- A working graphics driver with Vulkan or OpenGL support. Most distributions ship one out of the box; if you installed a driver yourself, keep it current.
- Roughly 1 GB of free disk space for the AppImage and its cache files, plus whatever space your game files require.
- A copy of Metroid Prime 4 Beyond that you legally own, with the game files accessible on your drive or on removable storage.
- A keyboard and mouse, or a controller you already use with your desktop.

## 🧰 First Launch Walkthrough

**Make the file executable.** Many desktop environments do this for you the first time you double-click the AppImage. If nothing happens, right-click the file, open its properties, and enable the option that allows it to run as a program.

**Open it.** Double-click the AppImage. A window appears, and after a short pause — a few seconds on most machines — the launcher screen shows up. The pause is the recompiled program loading its components; it happens only once per launch.

**Choose your game folder.** When prompted, browse to the directory containing your game files and confirm. The program scans the folder, verifies what it needs, and proceeds to the main menu.

**Set your controls.** Open the settings panel and check the input mapping. Keyboard and mouse bindings are already assigned; plug in a controller if you prefer one and the program will detect it.

**Adjust the picture.** Resolution, windowed or fullscreen mode, vertical sync, and a few quality options live in the same settings panel. Fullscreen is the usual choice for a game like this. If the image looks soft on a high-resolution display, raise the resolution setting.

**Start playing.** Select the launch option and the game begins. Saves, screenshots, and settings are written to your home folder under a project-specific directory, so they persist between launches.

## 🗂️ Keeping Things Organized

A tidy folder layout saves you headaches later. A simple approach is one folder named `mp4-recomp` that holds the AppImage itself, and a second folder named `gamefiles` that holds your game content. Point the program at `gamefiles` on first launch. When a new release is published, you download the fresh AppImage, drop it into the `mp4-recomp` folder, and continue as before — your game folder and your settings stay untouched.

Automatic backups are worth the two minutes they cost. Copy your save directory to an external drive every so often. Saves are small and losing a long playthrough to a failed drive is avoidable.

## 🛠️ Troubleshooting

**Nothing happens when I double-click the file.** The executable permission is missing. Right-click, open properties, and enable running the file as a program. Alternatively, open a terminal in the file's folder and type its name after `./`.

**The program starts and then closes immediately.** Check that the game folder you selected actually contains the files the program expects. If you pointed at a parent folder, point at the exact directory instead. Also confirm the download finished completely by comparing the file size on the releases page with the size of your copy.

**The window is black or the game fails to draw.** Update your graphics driver. Most rendering problems of this kind come from an outdated driver, and a restart after updating clears them up.

**It feels sluggish.** Lower the resolution or turn off vertical sync in the settings panel. Close other applications that compete for graphics memory, especially web browsers with many tabs open.

**My controller is not detected.** Plug it in before starting the program, then reopen the input settings. Some controllers need to be switched into a standard gamepad mode with a button combination.

**The program cannot find my game files after I moved them.** Reopen the settings dialog and pick the new location. The remembered path simply needs refreshing.

## ❓ Frequently Asked Questions

**Do I need to install anything else?** No. The AppImage carries its own dependencies and runs as-is.

**Does the download include the game?** No. mp4-recomp ships only the recompiled program. Your own game files are used at runtime.

**Can I share the AppImage with a friend?** Yes, the file is the project's published build. Your friend will need their own copy of the game files.

**Will new versions overwrite my saves?** No. Saves live outside the AppImage in your home folder, so replacing the AppImage keeps your progress.

**Why is the first launch slower than later ones?** The program builds a small cache the first time. Subsequent launches read that cache and start noticeably faster.

**How do I uninstall it?** Delete the AppImage. Optionally delete the settings and cache folder in your home directory plus your game folder if you no longer need them.

## 🔒 Legal & Safety

mp4-recomp distributes no game code, no game assets, and no copyrighted content from Metroid Prime 4 Beyond. The repository publishes a recompiled engine and the tooling that builds it. Everything the game itself needs comes from files you already own and supply locally. There are no bundled ROMs, no pre-packaged data archives, and no download links to copyrighted material anywhere in the project. Use the program with game files you obtained lawfully; that is both the intended design and the only supported way to run it.

## 💬 Community & Feedback

The releases page is the place to watch for new builds and to read what changed in each one. If something goes wrong, describe your distribution, your graphics driver, and the exact step that failed, along with any message the program displayed. Clear reports are the fastest route to a fix, and specific, reproducible steps help everyone who runs into the same problem afterward.

## 🙏 Credits

Thanks to everyone behind the MP4 Recomp static recompilation work, to the developers of the open-source tooling that makes single-file AppImage distribution practical, and to the users who test each release and report what they find. Their feedback is what turns a build into something a non-technical person can simply double-click.

Keywords: mp4-recomp, metroid prime 4, static recompilation, appimage, linux game, metroid prime 4 beyond, recompilation launcher, self-contained appimage, game preservation, native port