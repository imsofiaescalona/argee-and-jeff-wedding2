# Argee & Jeff — Wedding Invitation

## Open it in VS Code
1. Unzip this folder and open it in VS Code (File → Open Folder).
2. Install the "Live Server" extension, right-click `index.html` → "Open with Live Server".
   (Opening the file directly also works, but Live Server reloads as you edit.)

## Edit your details
All wording lives in one place: the `INVITE = { ... }` block near the bottom of `index.html`.
Anything in [brackets] is a placeholder.

## Photos
Everything is in `img/`. To add gallery photos, drop them in `img/` and list them in `INVITE.gallery`.

## Music
Put your song in the `audio` folder named `song.mp3`.

## RSVP
Outside Claude, the built-in reply saving isn't available. Paste a Google Forms
"pre-filled link" into `INVITE.rsvpFormLink` (use {name} {attending} {guests} {message}
where the answers go) so guests' replies are saved to your Google Sheet.
