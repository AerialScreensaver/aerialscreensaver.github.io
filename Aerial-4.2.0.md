What's new : 

- Add optional real-time motion smoothing for videos under 240 fps. This can be memory/gpu intensive but will bring smooth transitions to the videos you add through My Videos. With huge thanks to Joshua Michaels @zeromhz for this awesome contribution (and for many of the bug fixes below).   
- Aerial's UI is now translated in both French and Simplified Chinese  (thanks to @lijunyu726 for providing the Chinese translations). If you want to add another language, please reach out to me on GitHub or Discord. 
- If you use time based transitions, your paused wallpaper will also switch immediately when the time slice change (eg. day -> sunset) 
- Spanned mode can match physical display sizes. A new option in Settings → Displays makes the picture line up across displays with different DPI, with an editable size per display (in cm or inches, following your region).
- Numbers follow your region. Sizes, percentages and temperatures across the app and overlays now use your region's decimal separator and percent style by default.
- The popover's pointer matches the solid background when that option is on.

What's fixed :

Screen saver and wallpaper playback
- Fit to screen properly shows black bars around your content
- The screen saver no longer starts on a picture from a different moment or a different video than the one it then plays.
- No more freeze-then-jump when the video resumes after a wake, the lock screen or a fresh screen saver start.
- A video no longer restarts from its beginning when the screen saver starts while playback is paused.
- Fixed a brief stall when switching between a live feed and a video, or changing viewing mode.
- Fixed a wallpaper that could stay stuck after the Mac wakes from sleep.

Playlists
- Videos no longer repeat after a download finishes or the selection changes.
- A long pause no longer skips the next video.
- "Previous" now goes back on the first press, and no longer jumps forward when there is nothing to go back to.
- Choosing the video that is already playing restarts it instead of playing the next one.
- Jumping to a video on one display is no longer taken over by another display.
- The right video resumes after a restart when shuffle is on.

Downloads and cache
- A display switched to a collection with nothing downloaded now gets its first video right away, even when other displays already have videos.
- The first download for a new selection starts sooner.
- Fixed repeated removal of cached videos while a download was waiting or failing.
- Video replacement now runs on schedule, and monthly means a calendar month.

Wallpaper reliability
- The wallpaper comes back by itself after an update instead of leaving a grey desktop.
- Aerial no longer reports itself as the wallpaper when another wallpaper is actually showing.

Overlays
- The location overlay no longer hides the wrong text or stays hidden after a video change.
- Changing the description language now applies right away, including weather text.
- The clock overlay no longer leaves a stray space when AM/PM is hidden.
- Overlays now show on every video, not only those with location information.

App and windows
- Settings and Library windows now come to the front when opened from the Dock or the popover.
- Alerts no longer open behind other windows.
- The menu bar popover opens centred under its icon without jumping.
- Changing "Use solid popover background" while the popover is closed now takes effect.
- Empty sizes read "0 GB" instead of "Zero KB".

Important : 
- Requires macOS 26/27. See Aerial's website for older systems. 
- You can start fresh if you get stuck by deleting `/Users/Shared/Aerial`. It resets *everything*, including settings. 
- If you have an issue, please use Settings > Advanced > Export Diagnostics to generate the logs before posting about your issue in Discord or Github, it will help immensely !