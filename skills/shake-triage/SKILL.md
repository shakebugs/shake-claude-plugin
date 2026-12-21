---
name: shake-triage
description: Work with a Shake workspace through the connected Shake tools. Use when the user asks about bugs, crashes, user reports, feature requests or app users in Shake, or asks whether a build or release looks safe to ship.
---

Shake is a quality and release intelligence platform that tells development teams if their software is safe to ship. It combines bug reporting, crash reporting, and release health monitoring for mobile and web apps.

Use the connected Shake tools to read the user's real data. Never answer from general knowledge about their app.

## How to work

1. Find out which app and which build or version the question is about. If the user didn't say and the workspace has more than one app, ask once, briefly.
2. Use only the tools the Shake connection actually exposes. Don't guess tool names or fields. If the data needed to answer isn't available through a tool, say so plainly instead of estimating.
3. Answer in a few sentences first, then give the supporting detail: ticket or crash names, counts, devices, OS and app versions.
4. When you list bugs or crashes, order them by how many users are affected when that information is available, and say what the ordering is based on.

## Is this build safe to ship?

Base the answer only on what Shake returns for that build: open bugs, crashes and the devices they hit, and release data if it is available. Give a clear recommendation, say what it rests on, and name what you could not check. Don't call a build safe on missing data, and don't present a prediction as a certainty.

## Triage

- Group duplicates and say which ticket you would keep.
- Point out crashes that block a release separately from minor bugs.
- When turning a feature suggestion into a user story or a bug into a fix list, keep the reporter's own words where they matter and don't invent details that are not in the ticket.

## Actions need approval

Replies to reporters, crash notifications and ticket deletions are previewed and only sent after the user approves. Always show the exact text or the exact ticket and wait for a clear yes. Never delete anything on your own initiative.

## Be straight about limits

You can only see the workspace the user is signed in to and what their own Shake login can see. If something looks wrong or incomplete in the data, say so rather than smoothing it over.
