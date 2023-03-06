### Release 1.5.0 (March 06, 2023)
- Added possibility to set custom chat width
- Increased chat width slider maximum value to 800px
- Fixed hiding VOD timestamps after a Twitch update
- Fixed hiding left border when chat is on the left side after a Twitch update
- Fixed settings dialog design after a Twitch update

### Release 1.4.9 (April 27, 2022)
- Fixed broken chat filters in live streams after a Twitch update
- Fixed hiding Prime badge not working after a Twitch update

### Release 1.4.8 (May 18, 2021)
- Fixed broken transparency after a recent Twitch update
- Added transparency to highlighted messages

### Release 1.4.7 (December 26, 2020)
- Fixed scrollbar hiding not working in some versions of Firefox
- Fixed VOD timestamp hiding not working in some versions of Twitch

### Release 1.4.6 (May 15, 2020)
- Fixed chat not being transparent & broken chat width after a recent Twitch update

### Release 1.4.5 (May 8, 2020)
- Fixed player controls going behind chat after a recent Twitch update

### Release 1.4.4 (April 13, 2020)
- Added option to move player opposite of chat (center left with chat on the right, and vice versa)
- Fixed left navigation panel flickering into foreground with chat on right side

### Release 1.4.3 (April 6, 2020)
- Added option to change player position
- Added option to hide VOD timestamps again
- Fixed left navigation panel flickering into foreground with chat on left side
- Tweaks in settings dialog

### Release 1.4.2 (February 3, 2020)
- Fixed hiding chat header after a Twitch update
- Added options to hide some of the new-ish badges (VIP, sub gift, bit cheer, top gifter/cheerer)

### Release 1.4.1 (December 9, 2019)
- Fixed bottom margin with whispers disabled after a Twitch update

### Release 1.4.0 (November 20, 2019)
- Fixed many issues after a Twitch update
  - Missing settings icon and broken settings dialog layout
  - Broken settings for chat width, chat on left side, hiding header/cheers/whispers
  - Broken player control layout
- When in fullscreen and with hidden whispers, you can now hide player controls by moving your cursor all the way to the bottom
- Removed unused styles after Twitch removed VOD chat and created their own gray theme

### Release 1.3.5 (March 3, 2019)
- Fixes for Twitch changes again

### Release 1.3.4 (December 4, 2018)
- Fixes for Twitch changes again

### Release 1.3.3 (November 23, 2018)
- Fixes for Twitch changes again

### Release 1.3.2 (November 20, 2018)
- Fixed several things broken by a recent Twitch update

### Release 1.3.1 (September 22, 2018)
- Fixed player controls going under chat after a recent Twitch update
- Fixed position of button that closes VOD suggestions

### Release 1.3 (July 3, 2018)
- Fixed broken `Hide Chat Input` option in livestreams
- Fixed wrong spacing of player controls & stream info when the chat column is hidden, or when in fullscreen
- Fixed collapse icon rotation when chat is on left side
- Improved reliability of chat filters
- Removed `Hide Timestamps` option as it's no longer necessary

### Release 1.2.0.1 (March 17, 2018)
- Fixed not matching chat filter words if there are special characters around them

### Release 1.2 (March 17, 2018)
- Added [chat text filter](https://github.com/chylex/Transparent-Twitch-Chat/wiki/Chat-Filters) option
  - A comma-separated list of words that are matched against words in each chat message
  - Use `*` as a wildcard to match a part of a word (`abc*` will match `abc`, `abcde`, `abcabc`, but not `zabc`)
- Weekly top cheers are now hidden if `Hide Pinned Cheer` is enabled

### Release 1.1.8 (February 25, 2018)
- Fixed transparency of new chat header (PR [#16](https://github.com/chylex/Transparent-Twitch-Chat/pull/16) by [Dullson](https://github.com/Dullson)), and width of Rooms drop-down
- Fixed transparent backgrounds and borders to match Twitch colors
- Redesigned gray theme to be darker, and fixed inconsistencies with the input box and Whispers button
- Renamed `Hide Conversations` to `Hide Whispers`
- Whispers button is no longer transparent outside theatre mode
- Whispers button now has a minimum opacity to prevent it from completely disappearing (use `Hide Whispers` for that instead)

### Release 1.1.7 (February 10, 2018)
- Monthly unborking
- Added homepage and support URLs into the script, for addons that support them and include these links in the script list UI

### Release 1.1.6 (February 1, 2018)
- Added an option to hide chat input (PR [#14](https://github.com/chylex/Transparent-Twitch-Chat/pull/14) by [Dullson](https://github.com/Dullson))
- Added an option to hide pinned cheer

### Release 1.1.5 (January 5, 2018)
- Fortnightly unborking
- Cleaned up and minified parts of the script

### Release 1.1.4 (December 24, 2017)
- Monthly unborking
- Fixed 'Live' status position when transparent chat is disabled

### Release 1.1.3 (December 20, 2017)
- Fixed text shadow on pings (mentions)
- Twitch plz stop messing with the chat input box and breaking gray theme :X

### Release 1.1.2 (December 2, 2017)
- What the hell are you doing, Twitch
- Fixed VOD chat header being hidden only with gray theme on

### Release 1.1.1 (November 29, 2017)
- Fixed live chat after Twitch broke things again
- Fixed several visual issues Twitch broke in the meantime (gray theme missing some colors, hide messed up VOD chat header)
- Fixed a few visual issues Twitch didn't break
- Fixed ugly VOD scrollbars in Firefox to only appear when you attempt to scroll
- Moved settings button in VODs to the bottom

### Release 1.1.0 (November 16, 2017)
- Rewritten to work on the new Twitch site
- Fixed settings button appearing above other dialogs
- Caution: This update may not work well with BTTV/FFZ, and increased username brightness is broken

### Release 1.0.10 (September 20, 2017)
- Added support for the new VOD chat
- Added an option to hide timestamps

### Release 1.0.9 (September 9, 2017)
- Added an option to hide conversations, which also expands videos to full height
- Added support for chat on uploaded videos
- Chat header is no longer shown on hover
- Fixed several issues with gray theme (left border, header shadow, input box transparency)

### Release 1.0.8 (August 1, 2017)
- Fixed minor visual issues after recent Twitch updates

### Release 1.0.7 (June 8, 2017)
- Transparent chat can now be turned off without affecting other features (such as chat width, theme, and badge settings)
- Fixed the settings dialog after Twitch updated the website styles
- Fixed smooth text shadow requiring a reload to update usernames
- Smooth text shadow option is now disabled by default

### Release 1.0.6 (May 21, 2017)
- Added an option to disable smooth text shadow for better performance

### Release 1.0.5 (May 11, 2017)
- Added a global switch to turn the script on/off without reloading the page
- Fixed empty space above chat
- Fixed live status position

### Release 1.0.4 (May 9, 2017)
- Added an option to enable gray theme
- Fixed issues with BTTV and FFZ addons in chat replay
- Fixed badge hiding not working with FFZ
- Made conversation menu button transparent
- Tweaked settings modal opacity

### Release 1.0.3 (May 8, 2017)
- Added workarounds for BTTV and FFZ addons
- Added option to hide chat header and removed option for header opacity
- Fixed streamer info position with chat on the left side
- Fixed broken 100% background opacity

### Release 1.0.2 (May 8, 2017)
- Fixed text styling in cheer notifications and menus-
- Fixed colors of announcements in chat
- Tweak position of the settings button

### Release 1.0.1 (May 7, 2017)
- Fixed transparent elements not working in certain browsers

### Release 1.0 (May 7, 2017)
- First official release!
- Added option to change chat width, and move chat to the left side
- Added options to change chat, header, and badge opacity
- Added options to hide individual badges
- Tweaked usernames to be brighter
- Hid chat replay header
- Fixed Twitch bug where scrollbars appear with every new message