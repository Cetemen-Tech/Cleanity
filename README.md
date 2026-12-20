<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="Cleanity app icon">
</p>

<h1 align="center">Cleanity</h1>

<p align="center">
  <b>Disk space and file tools for the Mac.</b><br>
  See what takes up space, and remove only what you choose.
</p>

<p align="center">
  <a href="https://cleanitymac.com">Website</a> ·
  <a href="https://cleanitymac.com/download/">Download</a> ·
  <a href="https://cleanitymac.com/pricing/">Pricing</a> ·
  <a href="https://cleanitymac.com/help/">Help</a> ·
  <a href="https://cleanitymac.com/support/">Support</a>
</p>

> [!NOTE]
> **There is no source code here.** Cleanity is a closed-source, paid macOS app made by
> [Cetemen Tech](https://github.com/Cetemen-Tech). This repository is the public place for bug reports, feature
> requests and release notes. To get the app, use the [download page](https://cleanitymac.com/download/).

![The Disk Anatomy screen: folders sorted by size next to a ring map of the same folders](assets/disk-anatomy.jpg)

## What it does

Each tool opens with a start screen and does nothing until you press Scan.

- **Cleanup.** Caches, logs, developer build data and AI clutter, grouped by the app they belong to.
- **Uninstaller.** Removes an app together with its preferences, caches, containers, and login and background items.
  Leftovers finds the files of apps you already deleted.
- **Big & Forgotten.** Big files in your Home folder, on a connected disk or in any folder, by size or by when you last
  used them.
- **Duplicates.** Compares what is inside files, not their names. One copy of every file always stays.
- **Similar Images.** Puts shots of the same moment side by side and suggests the best one. The Photos library is left
  alone.
- **Disk Anatomy.** A map of your startup disk or an external disk, folder by folder, with search by name.
- **Performance.** Memory, the apps that use the most, and everything that starts when you log in.
- **Maintenance** (website version only). Built-in macOS tasks such as flushing the DNS cache or rebuilding the
  Spotlight index, each with a note on when it helps.
- **Privacy.** History and other traces that Safari, Google Chrome and macOS keep. Passwords, cards and addresses are
  never touched.

| Uninstaller | Big & Forgotten | Similar Images |
|---|---|---|
| ![The list of installed apps with the related files of one app](assets/uninstaller.jpg) | ![Big files listed with the date they were last used](assets/big-and-forgotten.jpg) | ![Two similar photos side by side with one marked as best](assets/similar-images.jpg) |

## Safe by design

- **You confirm everything.** Nothing is removed without your confirmation, and the confirmation says what will happen.
- **Careful defaults.** Anything that may hold your own data is marked **caution** and never checked for you.
- **Protected stays protected.** Protected system locations are never touched, and files that open apps are using are
  skipped.
- **A way back.** Uninstaller, Big & Forgotten, Duplicates, Similar Images and Disk Anatomy move files to the Trash, so
  you can put them back. Cleanup is different: everything except Xcode archives is deleted right away. Browser traces
  removed in Privacy can't be brought back either.
- **Honest numbers.** In Cleanup and Duplicates, the size shown is the space you will really get back.
- **Private.** No account, no analytics, no tracking. Everything Cleanity scans stays on your Mac.

## Pricing

- **Free:** scanning and reviewing, with no time limit.
- **Free trial:** every tool for 7 days, with no payment and nothing that renews.
- **Full version** (from cleanitymac.com): **$1.49** a month, **$9.99** a year, or **$19.99** once for a lifetime
  license. One license works on up to 3 Macs, with a 14-day refund.

A Mac App Store version is coming soon. Purchases there and on cleanitymac.com are separate. Details on the
[pricing page](https://cleanitymac.com/pricing/).

## Requirements

- **Mac:** macOS 15 or later, Apple silicon or Intel.
- **Full Disk Access:** optional. It lets Cleanity also see the Trash, Mail attachments, other apps' files and Safari
  data. Without it, Cleanity skips those places and tells you which ones.

The website version is signed and notarized by Apple. The interface is available in 39 languages.

## Questions

**Is Cleanity open source?**<br>
No. It is a closed-source, paid app. This repository holds no code; it is here for support and release notes.

**Can I get back what I removed?**<br>
Files moved to the Trash: yes, from Recently Removed (in Uninstaller: Recently Uninstalled), as long as they are still
in the Trash. What Cleanup deletes (everything except Xcode archives) and browser traces removed in Privacy can't be
brought back.

**I removed files, but my free space didn't grow. Why?**<br>
Files moved to the Trash free their space only after you empty the Trash. Time Machine may also keep deleted files on
your disk for a while as local snapshots.

**Why is Cleanity's number smaller than Finder's?**<br>
On a Mac, copies of a file can share the same space on disk, so removing one frees little or nothing. In Cleanup and
Duplicates, Cleanity shows the space you will really get back.

More in [Help](https://cleanitymac.com/help/).

## Guides

- [What is System Data on a Mac, and why is it so big?](https://cleanitymac.com/guides/mac-system-data/)
- [How to uninstall Mac apps completely, leftovers included](https://cleanitymac.com/guides/uninstall-mac-apps-completely/)
- [How to find duplicate files and similar photos on a Mac](https://cleanitymac.com/guides/find-duplicate-files-mac/)

## Support

- **Found a bug or want a feature?** [Open an issue](../../issues/new/choose). Please include your Cleanity version
  (shown in About Cleanity), macOS version, Mac model and where you got the app.
- **Licenses, purchases and refunds:** email [support@cleanitymac.com](mailto:support@cleanitymac.com).
- **Never post** license keys, order numbers or personal files in a public issue. Screenshots and exported lists can
  show the names of your files; check them first.

---

© 2026 Cetemen Tech. All rights reserved.
Mac, macOS, Finder, Safari, Spotlight and Time Machine are trademarks of Apple Inc. Google Chrome is a trademark of
Google LLC.
