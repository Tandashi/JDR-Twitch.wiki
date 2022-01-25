# V2.3.0
## Feature
- Added user favourites
- Update Songlist when configuration is changed during stream
- Twitch CSP (Content Security Policy) Support

## Bug fixes
- Searchbar not sized properly on Queue Page

---

# V2.2.1
## Feature
- Add an "About" Page
- Adding Links to Guides on the Configuration Page
- Small style changes that affect the Configuration Pages

## Bug fixes
- Queue Status not displayed correctly on bigger resolution screens

---

# V2.2.0
## Features
- A new `!leave` Command was added as well as the configuration page
- The state of the user that requested the song is now displayed on the Queue Overview page.
  - Whether the user is still in chat or has left (This only updates every 5min due to Twitch IRC limitations)
  - Will only displayed for non-mobile users (This is due to a current bug in the Twitch Extension Service: https://github.com/twitchdev/issues/issues/455#issuecomment-1003103488)
- Make it possible to copy the Queue Overview page Embed link (can be used to display the Queue on Stream)
- Smaller UI improvements and better text descriptions of features

## Bug fixes
- The chat Integration wasn't toggleable anymore


# V2.1.0
## Features
- Added Theming support. It is now possible to change the style of the Queue Overview Page. Documentation can be found [here](https://github.com/Tandashi/JDR-Twitch/wiki/Theming-Guide)
- Make Chat Announcements configurable. Allows for Streamers to disable certain notifications of the Bot in chat.
- Make it possible to display the Queue on Stream by appending a `&embed` to the Integration URL.

## Bug fixes
- The Extension did always load all pictures of the songs during start-up instead of only the needed once.