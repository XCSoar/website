---
title: "XCSoar 7.47.1 released"
created_at: 2026-12-19 21:30:00 +0100
author: folken
layout: post
---

XCSoar 7.47.1 is out.

This is a maintenance release on the 7.47 line. It adds a Manual circling
zoom mode, restores cruise zoom after a climb, and fixes WeGlide upload,
the OPERA rain radar, and several dialogue issues reported after 7.47.

## Downloads

- [XCSoar 7.47.1 downloads]({{ site.download_server_url }}/7.47.1/)
- [GitHub release](https://github.com/XCSoar/XCSoar/releases/tag/v7.47.1)
- [Full changelog](https://github.com/XCSoar/XCSoar/blob/v7.47.1/NEWS.txt)
- Android: [Google Play](https://play.google.com/store/apps/details?id={{ site.download_android_google_play_package_id }}),
  [F-Droid]({{ site.download_fdroid_url }}),
  or [APK]({{ site.download_server_url }}/7.47.1/ANDROID/XCSoar.apk)
- iOS: [App Store]({{ site.download_app_store_url }})
  or [IPA]({{ site.download_server_url }}/7.47.1/IOS64/xcsoar-signed.ipa)
- Windows 64-bit OpenGL: [installer](https://github.com/XCSoar/XCSoar/releases/download/v7.47.1/XCSoar-WIN64OPENGL-Installer.exe)
  or [portable zip](https://github.com/XCSoar/XCSoar/releases/download/v7.47.1/XCSoar-WIN64OPENGL.zip)
- Windows 32-bit OpenGL: [installer](https://github.com/XCSoar/XCSoar/releases/download/v7.47.1/XCSoar-WIN32OPENGL-Installer.exe)
  or [portable zip](https://github.com/XCSoar/XCSoar/releases/download/v7.47.1/XCSoar-WIN32OPENGL.zip)
- Linux: [amd64 .deb]({{ site.download_server_url }}/7.47.1/UNIX/xcsoar_7.47.1_amd64.deb)
- macOS: [disk image]({{ site.download_server_url }}/7.47.1/MACOS/XCSoar.dmg)
- Kobo: [KoboRoot.tgz]({{ site.download_server_url }}/7.47.1/KOBO/KoboRoot.tgz)

Updates in the app stores may take a little longer to appear.

## Highlights

Manual circling zoom remembers separate zoom levels for circling and
cruise. A pinch zoom made before entering or leaving a climb stays with
the flight phase in which it was set. Leaving a climb with circling zoom
on restores the saved cruise zoom.

The EUMETNET OPERA rain radar overlay shows the picture again. The old
cloud endpoint stopped serving the bucket, so the new primary endpoint
is used and the backup is tried when it fails.

## Fixes

WeGlide Upload Flight no longer fails with "Unreadable WeGlide server
reply" when the upload succeeded. The WeGlide task list shows the task
kind instead of a blank kind.

Replay uses one button to start or stop. Enter in a list dialogue acts
on the button that has keyboard focus. Analysis charts keep the same
width on every page.

The contest score of the previous contest no longer stays on screen
after another contest is selected during a flight.

See the [full changelog](https://github.com/XCSoar/XCSoar/blob/v7.47.1/NEWS.txt)
for the complete list.

— [Philipp Wollschlegel](https://github.com/lordfolken)
