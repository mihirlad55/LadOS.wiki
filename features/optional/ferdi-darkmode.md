## The Feature
This feature installs dark mode CSS themes to the following services:
- Google Calendar
- Facebook Messenger
- WhatsApp
- Trello

The feature obtains the most up-to-date CSS themes from GitHub or
userstyles.org.

The Google Calendar service also receives an additional webview patch to fix an
issue where the document loading before executing a piece of code causes a JS
error which prevents the darkmode.css from being injected.
See https://github.com/meetfranz/franz/issues/1223#issuecomment-639549834


## Configuration
This feature has no additional configuration.
