# Shake

Shake is a quality and release intelligence platform that tells development teams if their software is safe to ship. It combines bug reporting, crash reporting, and release health monitoring for mobile and web apps.

This plugin connects Claude to your Shake workspace through Shake's MCP server, and adds a skill that teaches Claude how to work with your bugs, crashes and users.

## What you can do

Ask Claude in plain language about what your users actually hit. For example:

- "What's crashing in the latest build, and on which devices?"
- "Which bug reports are still open, sorted by how many users hit them?"
- "Which device reports the most bugs in this app this month?"
- "Turn this feature suggestion into a short user story for our backlog."

Claude reads the answer straight from your Shake workspace, so it is based on your app's real history and not a general guess about mobile apps.

## Set up

1. Add the plugin in Claude.
2. When Claude asks you to connect Shake, sign in on the Shake dashboard and select Authorize. There is no API key to copy.
3. You need a Shake workspace. Create one for free at https://www.shakebugs.com.

The MCP server address is `https://mcp.shakebugs.com/mcp`.

## Data

The plugin sends your questions and the Shake data needed to answer them (tickets, crashes, app users) between Claude and your Shake workspace through mcp.shakebugs.com. It sees what your own Shake login sees. Replies to reporters, crash notifications and ticket deletions are previewed first and only sent after you approve them. The plugin itself stores nothing and does not send data to any other service. It is not intended for people under 18.

## Links

- Website: https://www.shakebugs.com
- Docs: https://docs.shakebugs.com
- MCP guide: https://docs.shakebugs.com/docs/mcp/overview
- Security: https://www.shakebugs.com/security
