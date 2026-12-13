# 5kclone

A run/walk interval timer for a phone browser. The whole app is `index.html`: no dependencies, no build step, no network requests.

- 9 weeks, 27 runs, following the [NHS Couch to 5K plan](https://www.nhs.uk/better-health/get-active/get-running-with-couch-to-5k/couch-to-5k-running-plan/)
- Pings and spoken prompts that play over music from other apps
- Touch lock, pause, skip, and resume after closing the page
- Progress is kept in the browser's localStorage under `5kclone-v1`, so it is separate for each web address

The ping volume is the `PING` constant. The spoken prompts use the phone's own text-to-speech voice. A content security policy in the page blocks every outside connection.

A personal project, not affiliated with the NHS or any other running app.
