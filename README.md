# FirePlayer for Windows and Mac

<p align="center">
  <a href="https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Setup.exe"><img src="buttons/download-windows.svg" width="376" alt="Download for Windows 10 and 11"></a>
  <a href="https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Mac.zip"><img src="buttons/download-mac.svg" width="376" alt="Download for Macs with an Apple chip, M1 or newer (beta)"></a>
</p>
<p align="center">
  <a href="https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Mac-Intel.zip"><img src="buttons/download-mac-intel.svg" width="400" alt="Download for older Macs with an Intel processor (beta)"></a>
</p>

The buttons always download the newest version, now 1.0.4. How to go on: [on Windows](#install-it-on-windows), [on a Mac](#install-it-on-a-mac).

> [!WARNING]
> **The Mac version is a beta that nobody has tried on a Mac yet.** It may not open, or not play. If something doesn't work, tell the person who sent you here what you saw.

FirePlayer has no films, channels or accounts of its own. What plays comes from the add-ons, playlists and files you add.

## Install it on Windows

For 64-bit Windows 11, and Windows 10 version 1809 or newer.

1. Choose **Download for Windows** above.
2. Open **FirePlayer-Setup.exe** from your downloads.
3. If Windows says "Windows protected your PC", choose **More info**, then **Run anyway**. It says so because the installer carries no paid certificate.
4. Go through the installer. It installs FirePlayer for you only and needs no administrator rights. FirePlayer is then in the Start menu.

The link behind the button, to send to others:

```
https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Setup.exe
```

## Install it on a Mac

For macOS 14 or newer.

1. See which Mac you have: open the Apple menu in the top left corner and choose **About This Mac**. If it lists a **Chip**, choose **Download for Mac** above. If it lists a **Processor**, choose **Download for older Macs with Intel**.
2. Open the ZIP file from your downloads. Safari may have unpacked it already. Then drag **FirePlayer** into your **Applications** folder.
3. Open FirePlayer from there. macOS says that it can't check the app, because it carries no paid certificate from Apple. Choose **Done**, not **Move to Trash**.
4. Open **System Settings › Privacy & Security**, scroll down to **Security** and choose **Open Anyway**. The button is there for about an hour after step 3. If macOS asks once more, choose **Open Anyway** or **Open**, and enter your Mac's password.

From then on FirePlayer opens like any other app.

**If there is no such button, or macOS says that FirePlayer is damaged,** open **Terminal**, paste this line, press Return and open FirePlayer again. The line takes the mark for downloaded files off FirePlayer, and off nothing else:

```
xattr -dr com.apple.quarantine /Applications/FirePlayer.app
```

The links behind the buttons, to send to others. For Macs with an Apple chip (M1 or newer):

```
https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Mac.zip
```

For Macs with an Intel processor:

```
https://github.com/ataahmed989/FirePlayer-Desktop-Releases/releases/latest/download/FirePlayer-Mac-Intel.zip
```

**Different on a Mac, for now:**

- HDR films are shown in standard range.
- Subtitles that are pictures, as on Blu-rays, look the way they were made and don't take on your subtitle style.
- Subtitles can't be lined up by listening to the film. Lining them up by the film's own subtitles, or by hand, works as on Windows.
- AV1 and VP9 films are decoded by the processor, which takes more power.

**If it doesn't work,** one file helps to find out why. In Finder choose **Go › Go to Folder…**, enter `~/Library/Application Support/FirePlayer/Logs` and send **fireplayer.log** to the person who sent you here. FirePlayer leaves passwords, keys and the private parts of links out of it. If that folder isn't there, FirePlayer never got as far as starting: send a photo of what macOS says instead.

## Updates

They come by themselves. When a newer version is out, FirePlayer offers it as it opens: choose **Update**. To look for one yourself, open **Settings › App › Check for updates**. FirePlayer installs only updates signed with its own key.

On a Mac:

- After an update macOS may ask for your Mac's password, so that FirePlayer can read its own entry in your keychain. Choose **Always Allow**.
- If macOS doesn't let FirePlayer replace itself, FirePlayer says so. Then download the new version here and put it in the place of the old one. Your profiles, settings and history stay.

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
   | **M3U playlist** | the playlist link, or **Choose a file…** for one on your computer |
   | **Xtream Codes** | server address, user name and password |
   | **Stalker portal** | portal address and MAC address; user name and password only if you were given them |

3. **TV guide link** and **Name** are optional.
4. Choose **Add playlist**. When the channels are ready, **Live TV** opens.

To update, change or remove a playlist later, choose it in **Settings › Playlists & EPG**. A kids profile doesn't have this part of Settings: switch to another profile first.

## Licences

Video is played by [libVLC](https://www.videolan.org/vlc/libvlc.html) 3.0.24 and LibVLCSharp 3.10.2, both under the GNU LGPL 2.1 or later. Their source code: [VLC 3.0.24](https://download.videolan.org/pub/videolan/vlc/3.0.24/vlc-3.0.24.tar.xz) and [LibVLCSharp 3.10.2](https://code.videolan.org/videolan/LibVLCSharp/-/tree/3.10.2). They are files of their own, in the program's folder or inside the Mac app, and can be replaced with your own builds. All licences are in the app, in Settings under App, and in the `Licences` folder that comes with it.
