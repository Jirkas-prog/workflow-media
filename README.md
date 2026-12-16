# WorkFlow Media

A Rust desktop downloader with built-in dark and light themes, a download queue and a separate media library. English and Czech are available in the setup guide and Settings.

[![Download for Windows](https://img.shields.io/badge/DOWNLOAD_FOR_WINDOWS-PORTABLE_EXE-c4fa67?style=for-the-badge&logo=windows&logoColor=152731)](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Windows-x64.exe)

[![Download Setup Builder](https://img.shields.io/badge/SETUP_BUILDER-WINDOWS_EXE-86c8db?style=for-the-badge&logo=windows&logoColor=152731)](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Setup-Builder-Windows-x64.exe)

[![Download update helper](https://img.shields.io/badge/UPDATE_EXISTING_APP-SMALL_EXE-86c8db?style=for-the-badge)](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Update-Windows-x64.exe)

[Česky](README.cs.md) · [Setup Builder guide](SETUP-BUILDER.md) · [Linux build guide](BUILD-LINUX.md) · [Build and release](BUILD.md) · [Test coverage](TESTING.md) · [Licenses](THIRD-PARTY.md)

[![Illustration of two active downloads and one queued video in WorkFlow Media](docs/previews/workflow-media.webp)](docs/previews/workflow-media.webp)

_Illustration of the download queue with sample media and transfer speeds._

<details>
<summary>Preview the Windows Setup Builder and update helper</summary>

| [Setup Builder](SETUP-BUILDER.md) | [Update helper](UPDATE.md) |
| --- | --- |
| [![Illustration of the final setup step with settings and installation folders](docs/previews/media-setup.webp)](docs/previews/media-setup.webp) | [![Illustration of the Windows progress dialog and the three update stages](docs/previews/media-updater.webp)](docs/previews/media-updater.webp) |

_Illustrations of two separate tools. Setup Builder prepares an installer for another computer. The update helper saves the queue, verifies the release and restarts the app._

</details>

[Browse the full project catalog](https://github.com/Jirkas-prog/Jirkas-prog/blob/main/catalog.md)

## Features

- App-owned light/dark palettes, independent of Windows/Linux system colors. Choose **Application theme** in Settings or either setup guide; old presets default to Dark.
- Native Rust UI using egui/eframe, including menus, scrollbars, vector navigation icons and a virtualized table.
- MP4/MKV video and MP3 audio, best available quality by default, with individual service presets.
- YouTube, Facebook, Instagram, TikTok, Vimeo and other sites supported by yt-dlp; separate Rust FastShare account/search/downloads.
- yt-dlp handles media extraction and downloads, Deno handles YouTube JavaScript, and FFmpeg joins/converts media. Windows bundles these tools inside one EXE; no manual Python or media-tool installation is required.
- Multiple cookie profiles from Chrome, Brave, Firefox, Edge, Chromium, Opera or Vivaldi, with automatic refresh and ordered account fallback. Available in Settings and both setup guides; a Netscape cookies.txt export remains available.
- Clipboard monitoring for selected services, autostart and a tray menu. Minimize keeps the taskbar button; closing hides to the tray.
- One running instance per user profile: opening the EXE again restores the existing window.
- Header menus for sorting/filtering, optional columns, file information, copy/move without overwriting, and confirmed recycle-bin deletion.
- Signed GitHub release updates, checked manually or automatically when enabled.
- Up to 16 parallel downloads and a setup guide that can be reopened from Settings.
- A separate Windows Setup Builder that creates one EXE to download, verify, install and configure the app for someone else.

## Windows

Download the portable x64 EXE into a writable folder and open it. The initial guide asks about background startup, clipboard monitoring, update preferences, language, folder, format, quality and browser cookies. Windows may show an administrator prompt for the initial setup check; normal operation runs without elevation.

The Windows download is one executable. On the first media operation it extracts the bundled tools into a versioned `tools` folder in its user-data directory; this takes a few seconds. Later operations reuse the verified cache. Only the main application includes these media tools. Setup Builder creates a separate recipient installer of approximately **4 MB** containing the downloader and chosen settings; the full app is downloaded at installation time. The app creates `WorkFlow Media.preset.json` beside itself and stores the queue/library separately in the user's application-data directory. Completed downloads stay in the selected destination. Interrupted media streams are kept in `.workflow-partials` inside that destination for resume.

FastShare username, password and session are encrypted with Windows DPAPI. They are not placed in the portable preset. **Sign out and forget** removes the stored credentials. On Linux the application uses Secret Service; without an available, unlocked keyring it reports a storage error instead of saving the password in plain text.

## Update an existing installation immediately

Download the **small update helper** above and run it while WorkFlow Media is running, including when it is hidden in the tray. It saves and stops the queue, checks the signed stable GitHub release, replaces the application and restarts it without a confirmation prompt. Only then do interrupted and queued downloads continue. Manually paused jobs and a globally paused queue remain paused. Settings, credentials, completed files and partial downloads are retained.

The helper contains no media tools; it downloads the full application during the update. It never downgrades a newer installation. A download/verification failure restarts the previous app and reports the error. If the app cannot stop safely, no executable is replaced. Rust versions 0.8.0–0.8.5 use a compatibility adapter for their existing Quit dialog (which can appear briefly); 0.8.6 and newer use direct cooperative shutdown. The app and helper must run as the same Windows user at the same privilege level. See [update details](UPDATE.md).

## Prepare an installation for someone else

Open **WorkFlow Media Setup Builder**, go through its five steps and choose **Create installer EXE**. Share the resulting file. The recipient opens it, approves the administrator check, and the installer downloads the latest signed release, writes the prepared preset and launches the application. Internet access is required during installation.

By default, the app goes into **Documents → WorkFlow Media** and its shortcut onto **Desktop**. Both locations are configurable and resolved from the recipient's Windows special folders, including OneDrive redirection. Passwords, cookies and your local files are excluded. See the [full guide](SETUP-BUILDER.md).

## Service compatibility

Websites change their APIs and can require authentication, cookies, region access or CAPTCHA. This release's live media validation covers YouTube MP4/MKV/MP3. Facebook, Instagram, TikTok and Vimeo support depends on the URLs/extractors and is not a guarantee that every post, playlist or private video can be downloaded. Unsupported or encrypted streams report an error; DRM is not bypassed.

MP4/MKV use the best available streams within the selected resolution cap and remux without upscaling. MP3 conversion uses FFmpeg, including Opus input. Unknown source resolution cannot be reliably limited. Linux builds use desktop GTK/AppIndicator libraries for the tray; clipboard and tray behavior also depends on the desktop environment, particularly on Wayland.

## Browser cookies

Enable **Settings → Cookies and browser profiles → Use browser cookies**. Choose one of three modes:

- **One default profile:** yt-dlp chooses the selected browser's default/recent profile.
- **Try selected profiles in order:** click **Find profiles**, tick the accounts to use, and reorder them with the arrow buttons.
- **Load all browser cookies:** select the browsers to search. All their discoverable profiles are used, including newly created profiles. Click **Find profiles** to set their priority with the arrows without reading cookies, or **Load all browser cookies** to refresh snapshots immediately. Saved priorities survive rescanning and refresh; new accounts go last.

**Every link is tried without cookies first**, including metadata inspection. Public downloads do not read cookie files, scan browser profiles or refresh snapshots. Accounts are tried only after an access/sign-in failure.

For example, six Chrome profiles and two Brave profiles remain eight separate identities. On a sign-in, private-content or access error, the downloader tries the next identity and stops at the first successful download. An unreadable profile is skipped. Cookies and partial downloads from different accounts are never merged. Network failures, disk errors, cancellation and HTTP 429 rate limits stop the attempt instead of cycling through accounts. Only accounts that actually have access can retrieve the content.

**Automatically refresh profile cookies** is on by default when browser cookies are used. Snapshots are refreshed only when authentication is needed, at most once per minute per profile. When disabled, the last saved snapshot is reused; the initial load is still automatic. If automatic refresh fails, an existing snapshot remains usable. **Refresh cookies now** reports failures without replacing a good snapshot. Expired sign-ins must be renewed in the browser; the app does not renew browser logins itself.

Saved snapshots use Windows DPAPI or the Linux Secret Service keyring. The downloader receives a temporary, single-profile cookie file that is removed after the attempt. Profile choices and local paths are preferences; cookie values are never placed in the portable preset. **Forget saved cookies** removes the snapshots; the next use loads them again. Disable browser cookies to stop future automatic reads. The app does not ask for the browser password or elevate the downloader.

The normal setup guide has the same controls. Setup Builder offers a single default profile or **Load all browser cookies**, browser selection and automatic refresh. Generated installers transfer only those preferences and discover profiles on the recipient's computer; they never include the author's profile paths, account names or cookies.

If the cookie database is locked, close the browser, including background processes. Modern Chromium-based browser encryption can prevent access even when the browser is closed. The app reports this; use Firefox or your own Netscape-format cookies.txt export instead. Selecting a browser does not guarantee access to private, region-restricted, protected or removed content. See the [yt-dlp cookie FAQ](https://github.com/yt-dlp/yt-dlp/wiki/FAQ#how-do-i-pass-cookies-to-yt-dlp).

## Source

Application code, build scripts, the locked dependency versions and release-signing instructions are included. The old Windows Forms implementation is not required to build or run this project. See [BUILD.md](BUILD.md).
