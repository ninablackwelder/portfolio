# Event Photo Drop (demo)

**[Open the live demo](https://ninablackwelder.github.io/portfolio/event-photo-drop/)** · or download [`index.html`](index.html) and open it in any browser.

A single shareable link where event guests and volunteers send their photos, and an organizer approves them before they appear on the public website or in a members-only photo book.

> This is a demonstration version. The organization ("Maple Hollow Neighbors"), names, and images are fictional, and everything runs in the browser; nothing is uploaded or stored. The production version runs for a real community organization on its own hosting with a member portal.

## The problem
Volunteer organizations host frequent events, yet the photos stay scattered across attendees' phones. Collecting them by text or email is slow, files arrive without context, and nothing reaches the website without manual effort.

## What it does
1. **Guest photo link.** A mobile-friendly page, opened from a link or QR code, with no account or app required. Guests select up to 100 photos at once, mark each as *members only* or *website too*, and confirm they have permission to share.
2. **Privacy by default.** Each image is resized in the browser before upload, which shortens upload time and removes embedded camera data such as GPS coordinates. Only the date taken is kept, so each photo is filed under the correct event.
3. **Organizer review.** Every submission waits in a review queue showing the sender, date, and sharing choice. The organizer approves or declines each photo, or approves a batch at once, and receives one summary notification per batch.
4. **Automatic publishing.** Approved photos appear, grouped by event, in the public gallery and the member photo book according to the sender's choice.

The production version adds spam protection, rate limits, server-side re-encoding, and a link the organizer can open or close at any time.

## Built with
HTML, CSS, and JavaScript (demo); PHP and SQLite (production).

