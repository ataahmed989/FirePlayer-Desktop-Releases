# FirePlayer for Windows

[![Download FirePlayer 1.0.3 for Windows](https://img.shields.io/badge/Download_FirePlayer-1.0.3_for_Windows-0A84FF?style=for-the-badge)](https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Setup.exe)

For 64-bit Windows 11, and Windows 10 version 1809 or newer. This link always downloads the newest version:
`https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Setup.exe`

## Install it

1. Choose the download button above.
2. Open **FirePlayer-Setup.exe** from your downloads.
3. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. It says so because the installer carries no paid certificate.
4. Go through the installer. It installs FirePlayer for you only and needs no administrator rights. FirePlayer is then in the Start menu.

**Updates come by themselves.** When a newer version is out, FirePlayer offers it as it opens: choose **Update**. To look for one yourself, open **Settings › App › Check for updates**. FirePlayer installs only updates signed with its own key.

FirePlayer has no films, channels or accounts of its own. What plays comes from the add-ons, playlists and files you add.

## Add an add-on, for films and shows

FirePlayer works with Stremio add-ons that list streams.

1. In your browser, open the add-on's own website and set it up there. If you use a debrid service, that is where you choose it.
2. Copy the add-on's install link: right-click its **Install** button and copy the link address. It begins with `stremio://` or `https://`.
3. In FirePlayer, open **Settings › Add-ons**.
4. Choose your add-on under **Your add-ons**. If it isn't there, choose **Add another add-on**.
5. Paste the link and choose **Add**. FirePlayer tries the add-on and says when it is ready.

The link carries your account, so don't share it. To replace or remove an add-on later, choose it in the same list.

## Add a playlist, for live TV

1. Open **Settings › Playlists & EPG** and choose **Add a playlist**.
2. Choose the kind your TV provider gave you, and fill it in:

   | Kind | What to enter |
   |---|---|
   | **M3U playlist** | the playlist link, or **Choose a file…** for one on your PC |
   | **Xtream Codes** | server address, user name and password |
   | **Stalker portal** | portal address and MAC address; user name and password only if you were given them |

3. **TV guide link** and **Name** are optional.
4. Choose **Add playlist**. When the channels are ready, **Live TV** opens.

To update, change or remove a playlist later, choose it in **Settings › Playlists & EPG**. A kids profile doesn't have this part of Settings: switch to another profile first.

## Licences

Video is played by [libVLC](https://www.videolan.org/vlc/libvlc.html) 3.0.24 and LibVLCSharp 3.10.2, both under the GNU LGPL 2.1 or later. Their source code: [VLC 3.0.24](https://download.videolan.org/pub/videolan/vlc/3.0.24/vlc-3.0.24.tar.xz) and [LibVLCSharp 3.10.2](https://code.videolan.org/videolan/LibVLCSharp/-/tree/3.10.2). They are files of their own in the program's folder and can be replaced with your own builds. All licences are in the app, in Settings under App, and in the `Licences` folder beside it.
