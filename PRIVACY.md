# Attention Pause privacy policy

Updated December 23, 2026 · Version 1.1.1

Attention Pause processes webcam frames on your device to pause and resume a video in the tab you select. There is no account, analytics service, remote inference or developer-operated data collection.

**Still using version 1.0.0?** Camera processing also happens on your device in that version. When enabled, it can control multiple YouTube tabs, and the camera can stay active until you switch it off. The single-tab controls and optional playback counts described below apply to version 1.1.1.

## Camera

When you enable monitoring and a video plays, the extension requests video only. It never requests microphone audio. The local model estimates face presence, head direction and eye closure. Sleep mode uses eye closure to pause playback. If no face is detected, a brightness check helps distinguish absence from low light. The extension does not identify you, record footage, store frames or upload images.

The detector remains active during an automatic pause so it can tell when you return. It stops when you turn monitoring off, close the selected tab, or the selected page no longer has a playing or automatically paused video. Settings has a separate camera preview that you start explicitly. Stop it with Stop or leave the settings tab.

## Data in Chrome

- Browser session storage holds monitoring state, the selected tab and document IDs, detector status and the latest diagnostic reading when requested. Readings may include angles, lighting and an attention reason. Monitoring state clears when monitoring ends. The latest reading clears when playback monitoring stops.
- Local storage holds preferences and your calibrated neutral head angles. Optional statistics count automatic pauses, successful automatic resumes and seconds rewound. They start off. Clear deletes the counters. Turning off statistics also deletes them. Reset all to defaults clears calibration and switches off statistics.
- The extension checks the current site's address to determine compatibility and reads playback state locally. It does not save video titles, URLs or browsing history. It does not transmit settings or readings to a server.

## Access and controls

YouTube site access lets the extension reconnect to the selected video tab after a reload. Other supported sites use temporary activeTab access. Scripting connects the player after you enable monitoring. When you open Settings from a video, its local extension URL can contain the numeric tab ID so the extension knows which tab to start. Offscreen runs the camera and bundled detection model. Storage keeps the local preferences and session state described above. The extension makes no external requests for detection or analytics. Opening the developer link visits an external website.

You can revoke camera access in Chrome’s site settings. Removing the extension deletes its Chrome storage.

## Contact

Email [Chandanpreet Singh](mailto:chandanpreet707@gmail.com) with privacy questions.
