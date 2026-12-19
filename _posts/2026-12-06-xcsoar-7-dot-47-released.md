---
title: "XCSoar 7.47 released"
created_at: 2026-12-06 17:00:00 +0100
author: folken
layout: post
---

XCSoar 7.47 is out.

This is a large release, with WeGlide QR-code sign-in, SoaringScoring,
LiveTrack24 tracking, OGN traffic on the ground, a restore of an unfinished
flight, and waypoint filters on the map.

## Downloads

- [XCSoar 7.47 downloads]({{ site.download_server_url }}/7.47/)
- [GitHub release](https://github.com/XCSoar/XCSoar/releases/tag/v7.47)
- [Full changelog](https://github.com/XCSoar/XCSoar/blob/v7.47/NEWS.txt)
- Android: [Google Play](https://play.google.com/store/apps/details?id={{ site.download_android_google_play_package_id }}),
  [F-Droid]({{ site.download_fdroid_url }}),
  or [APK]({{ site.download_server_url }}/7.47/ANDROID/XCSoar.apk)
- iOS: [App Store]({{ site.download_app_store_url }})
  or [IPA]({{ site.download_server_url }}/7.47/IOS64/xcsoar-signed.ipa)
- Windows 64-bit OpenGL: [installer](https://github.com/XCSoar/XCSoar/releases/download/v7.47/XCSoar-WIN64OPENGL-Installer.exe)
  or [portable zip](https://github.com/XCSoar/XCSoar/releases/download/v7.47/XCSoar-WIN64OPENGL.zip)
- Windows 32-bit OpenGL: [installer](https://github.com/XCSoar/XCSoar/releases/download/v7.47/XCSoar-WIN32OPENGL-Installer.exe)
  or [portable zip](https://github.com/XCSoar/XCSoar/releases/download/v7.47/XCSoar-WIN32OPENGL.zip)
- Linux: [amd64 .deb]({{ site.download_server_url }}/7.47/UNIX/xcsoar_7.47_amd64.deb)
- macOS: [disk image]({{ site.download_server_url }}/7.47/MACOS/XCSoar.dmg)
- Kobo: [KoboRoot.tgz]({{ site.download_server_url }}/7.47/KOBO/KoboRoot.tgz)

Updates in the app stores may take a little longer to appear.

## WeGlide and SoaringScoring

Sign in to WeGlide with a QR code and approve it on the phone. Copilot
thermal and vario layers then appear on the map. The task declared on
WeGlide loads at startup and is declared to the logger.

SoaringScoring works the same way: sign in, load the contest task, and
upload the flight from the logger. XCSoar stores no password or API key.

## Tracking and traffic

LiveTrack24 tracking works again on its current service. After landing,
XCSoar can ask how the flight ended.

Open Glider Network traffic is shown on the ground as well as in the air.
The FLARM position can be relayed through the XCSoar Cloud where no
receiver hears it. Relaying is off by default.

## Flight restore and polar

Startup asks before restoring ballast, crew weight, bugs, QNH, the
forecast temperature, the Goto and the checklist ticks of an unfinished
flight.

The polar stays unset until a plane is chosen. The map then shows "No
polar" and the GPS status.

## Map and data

Waypoint types drawn on the map can be filtered, including airports that
are not ICAO. Circling zoom follows the turn being flown. Map labels are
outlined text, and the menu and zoom buttons are translucent rounded
buttons.

Site files already on the device can be updated when XCSoar starts. A
file updated in the File Manager loads without a restart.

## Platforms

On Android, an exported flight can be shared, an IGC file opens in
replay, and the launcher icon can start Fly or Simulator mode. iOS can
scan a task QR code with the camera.

Linux has signed AppImages and Fedora and openSUSE packages from the
Open Build Service.

Thanks to everyone who tested 7.47 and reported problems.

— [Philipp Wollschlegel](https://github.com/lordfolken)
