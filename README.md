<div align="center">

<a href="https://top-video-downloader.com/en/"><img src="docs/banner.jpg" alt="Top Video Downloader: 4K or MP3 in 2 clicks. Free for Windows, macOS and Linux" width="820"></a>

# Top Video Downloader

**Paste a link. Pick a quality. It lands on your disk.**

A free desktop app that saves video and audio from YouTube, TikTok, VK, Twitch and 60+ other sites.<br>
The files travel straight from the site to your computer and never pass through our servers.

<a href="https://github.com/Betreazen/top-video-downloader-app/releases/latest"><img src="https://img.shields.io/github/v/release/Betreazen/top-video-downloader-app?display_name=tag&label=download&color=C6FF00&labelColor=07070F&style=for-the-badge" alt="Download the latest release"></a>
<a href="https://github.com/Betreazen/top-video-downloader-app/releases"><img src="https://img.shields.io/github/downloads/Betreazen/top-video-downloader-app/total?label=downloads&color=C6FF00&labelColor=07070F&style=for-the-badge" alt="Total downloads"></a>
<img src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-07070F?style=for-the-badge" alt="Windows, macOS, Linux">

[Website](https://top-video-downloader.com/en/) · [Which sites work today](https://top-video-downloader.com/status/) · [Changelog](https://top-video-downloader.com/en/changelog/) · [Telegram](https://t.me/topvideodownloader) · [**По-русски**](#по-русски)

</div>

<br>

<p align="center"><img src="docs/quality.webp" alt="Choosing a quality: 2160p, 1440p, 1080p, 720p and audio only" width="760"></p>

## Download

Grab the file for your system from **[the latest release](https://github.com/Betreazen/top-video-downloader-app/releases/latest)**. yt-dlp, FFmpeg and everything else the app needs come inside the installer.

| System | File | |
|---|---|---|
| **Windows 10/11** x64 | `…_x64-setup.exe` | Recommended. Speaks English or Russian, following your Windows language |
| Windows x64, managed installs | `…_x64_en-US.msi` | |
| **macOS** on Apple Silicon | `…_aarch64.dmg` | M1 and newer; there is no Intel build |
| **Linux** x86_64 | `…_amd64.AppImage` | `chmod +x` and run |
| Debian / Ubuntu x86_64 | `…_amd64.deb` | |

## What's in 2.0

<table>
<tr>
<td width="50%" valign="top">
<img src="docs/playlist.webp" alt="Picking videos from a channel">
<br><b>Whole playlists, channels and profiles</b><br>
Up to 1,000 videos from one link, with All, None or First N. TikTok and Instagram profiles too, or a .txt file full of links.
</td>
<td width="50%" valign="top">
<img src="docs/history-search.webp" alt="Searchable download history">
<br><b>History you can search</b><br>
Find what you saved last month and press Download again. Filename templates, a tray icon and a light theme are in there as well.
</td>
</tr>
</table>

- **Subscriptions.** Follow a channel or playlist and new videos arrive by themselves while the app runs. They never spend credits.
- **Just the part you need.** Cut by time or chapter, no re-encoding. SponsorBlock can mark or remove sponsor segments on YouTube.
- **Video as you like it.** MP4, or MKV when the source can't be stored in MP4. As high as the source goes: 1080p, 1440p, 4K, 8K.
- **Audio as you like it.** MP3, M4A, Opus, FLAC or WAV, with cover art, tags and chapters written into the file. Subtitles embedded or as `.srt`.
- **A pause that really pauses.** Downloads continue from where they stopped, even after you close the app. Speed limit, proxy, 1 to 5 downloads at once.
- **Sign in your way.** An emailed code, Google or Telegram.

## Sites

63 sites are checked **every night** by downloading a real video with the app's own engine, and the results are public, failures included: **[status page](https://top-video-downloader.com/status/)**.

Some sites need you to sign in through Platform logins in the app. Those logins are encrypted on your computer and never sent to us. DRM-protected services are not supported.

## Free and paid

| | |
|---|---|
| **No account** | 3 trial downloads |
| **Free account** | 10 downloads a day up to 720p, no ads |
| **Credits** | 1 credit = 1 download above 720p or beyond the daily quota. 4K costs the same as 1080p. Credits don't expire and are charged only when a download succeeds |
| **Subscription or lifetime** | Unlimited downloads at any quality. Lifetime covers 2 computers, family lifetime covers 3 |

Prices are on the [website](https://top-video-downloader.com/en/pricing/). Payment is in crypto, one time, with no auto-renewal.

## Is it safe to install?

The installers are **not code-signed yet**, so your system will warn you the first time:

- **Windows:** "Windows protected your PC" → **More info** → **Run anyway**.
- **macOS:** System Settings → Privacy & Security → **Open Anyway**.

You can check the file yourself first. Every release lists its hashes in `SHA256SUMS`:

```powershell
# Windows
Get-FileHash .\top-video-downloader_2.0.0_x64-setup.exe -Algorithm SHA256
```

```bash
# Linux (with SHA256SUMS next to the file)
sha256sum --ignore-missing -c SHA256SUMS
# macOS: compare the result with the file's line in SHA256SUMS
shasum -a 256 top-video-downloader_2.0.0_aarch64.dmg
```

After that, updates of the app and of yt-dlp are verified against an Ed25519 signature before they run.

## Privacy

Videos go from the site directly to your computer. Links and video titles never reach our servers. Your account needs only an email or a Telegram or Google sign-in, and anonymous statistics can be switched off in Settings.

## Guides

[YouTube](https://top-video-downloader.com/en/download/youtube/) · [TikTok](https://top-video-downloader.com/en/download/tiktok/) · [Instagram](https://top-video-downloader.com/en/download/instagram/) · [VK](https://top-video-downloader.com/en/download/vk/) · [Twitch](https://top-video-downloader.com/en/download/twitch/) · [Rutube](https://top-video-downloader.com/en/download/rutube/) · [OK.ru](https://top-video-downloader.com/en/download/ok/)

## Help and news

Questions and bug reports go to **[Telegram](https://t.me/topvideodownloader)**. Public questions and reviews are welcome in [Discussions](https://github.com/Betreazen/top-video-downloader-app/discussions).

[YouTube](https://www.youtube.com/@top_video_downloader) · [X](https://x.com/topvideodl) · [TikTok](https://www.tiktok.com/@topvideodownloader) · [Instagram](https://www.instagram.com/topvideodownloader/)

## License

Top Video Downloader is proprietary freeware with optional paid features. This repository hosts the official installers and checksums, not the source code. See [LICENSE.md](LICENSE.md) and the [EULA](https://top-video-downloader.com/legal/eula).

The app bundles open-source components under their own licenses, including [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org) and [Deno](https://deno.com).

Please download only what you have the right to download.

---

<a name="по-русски"></a>

## По-русски

**Вставил ссылку, выбрал качество, файл на диске.**

Бесплатная программа для Windows, macOS (Apple Silicon) и Linux. Скачивает видео и аудио с YouTube, TikTok, VK, Rutube, Twitch и ещё 60+ сайтов. Файлы идут с сайта прямо на ваш компьютер, через наши серверы они не проходят.

**[⬇ Скачать последнюю версию](https://github.com/Betreazen/top-video-downloader-app/releases/latest)** · [Сайт](https://top-video-downloader.com/) · [Какие сайты работают сегодня](https://top-video-downloader.com/status/) · [Поддержка в Telegram](https://t.me/topvideodownloader)

| Система | Файл |
|---|---|
| **Windows 10/11** x64 | `…_x64-setup.exe` (установщик на русском) или `…_x64_en-US.msi` |
| **macOS** на Apple Silicon | `…_aarch64.dmg` |
| **Linux** x86_64 | `…_amd64.AppImage` или `…_amd64.deb` |

**Что нового в 2.0:**

- Плейлисты, каналы и профили по одной ссылке, до 1000 видео.
- Подписки: новые видео с канала скачиваются сами и не тратят кредиты.
- Можно скачать только часть видео, по времени или по главе. SponsorBlock для YouTube.
- MP4 (при необходимости MKV) до 4K и выше, MP3, M4A, Opus, FLAC, WAV, субтитры.
- Настоящая пауза: загрузка продолжится с того же места, даже если закрыть программу.
- Вход по коду из письма, через Google или Telegram.

**Сколько стоит.** Без аккаунта 3 пробные загрузки. С бесплатным аккаунтом 10 загрузок в день до 720p, без рекламы. Выше 720p нужны кредиты, подписка или покупка навсегда: [цены на сайте](https://top-video-downloader.com/pricing/). Оплата криптовалютой, без автопродления.

**Безопасно ли ставить.** Установщики пока не подписаны сертификатом, поэтому при первом запуске система предупредит:

- Windows: «Система Windows защитила ваш компьютер» → «Подробнее» → «Выполнить в любом случае».
- macOS: Системные настройки → Конфиденциальность и безопасность → «Всё равно открыть».

Хеши всех файлов лежат в `SHA256SUMS` каждого релиза. Обновления программы и yt-dlp проверяются по подписи Ed25519 перед запуском.

**Инструкции:** [YouTube](https://top-video-downloader.com/download/youtube/) · [VK](https://top-video-downloader.com/download/vk/) · [TikTok](https://top-video-downloader.com/download/tiktok/) · [Rutube](https://top-video-downloader.com/download/rutube/) · [Одноклассники](https://top-video-downloader.com/download/ok/)

Лицензия: проприетарная бесплатная программа, [лицензионное соглашение](https://top-video-downloader.com/legal/eula).
