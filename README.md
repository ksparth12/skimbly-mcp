<p align="center">
  <a href="https://skimbly.com/ai"><img src="assets/hero.jpg" alt="Skimbly, your AI social media manager inside Claude and ChatGPT" width="100%"></a>
</p>

<h1 align="center">Skimbly MCP server</h1>

<p align="center">
  Write, schedule and publish social media posts to seven networks,<br>
  from Claude, ChatGPT or any app that speaks MCP.
</p>

<p align="center">
  <a href="https://skimbly.com/ai"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://skimbly.com/api#mcp"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://skimbly.com/pricing"><b>Pricing</b></a> &nbsp;·&nbsp;
  <a href="https://skimbly.com/help"><b>Help</b></a>
</p>

<p align="center">
  <a href="https://mcptry.com/servers/com.skimbly/skimbly"><img src="https://mcptry.com/badge/com.skimbly/skimbly" alt="Skimbly on mcptry: live status and score" height="20"></a>
  <a href="https://glama.ai/mcp/connectors/com.skimbly/skimbly"><img src="https://glama.ai/mcp/connectors/com.skimbly/skimbly/badges/score.svg" alt="Skimbly MCP connector on Glama" height="20"></a>
</p>

<p align="center">
  <img src="assets/networks.png" alt="Bluesky, LinkedIn, Threads, Facebook, Instagram, Pinterest and X" width="560">
</p>

## One address, every app

```
https://skimbly.com/mcp
```

Skimbly is a hosted MCP server. There is nothing to install or run: add the address to your AI app, sign in with your Skimbly account, and ask for a post in plain words.

## Set up in two minutes

<table>
  <tr>
    <td width="33%"><img src="assets/step-add.jpg" alt="Add custom connector with the address skimbly.com/mcp"></td>
    <td width="33%"><img src="assets/step-allow.jpg" alt="Connected apps in Skimbly settings"></td>
    <td width="33%"><img src="assets/step-ask.jpg" alt="A post added to the queue from a chat"></td>
  </tr>
  <tr>
    <td valign="top"><b>1. Add Skimbly to your AI app</b><br>In Claude or ChatGPT, add <code>skimbly.com/mcp</code> as a custom connector.</td>
    <td valign="top"><b>2. Sign in and allow</b><br>The app opens Skimbly. Log in and choose Allow. No keys to copy.</td>
    <td valign="top"><b>3. Ask for your first post</b><br>Say what to post and when: a draft, a set time, your queue or right now.</td>
  </tr>
</table>

## Connect your app

<img src="assets/apps.jpg" alt="Skim plugging Claude, ChatGPT and Cursor into Skimbly" width="100%">

<details open>
<summary><b>Claude and ChatGPT</b></summary>
<br>

Open Settings, then Connectors, and add a custom connector with the address <code>https://skimbly.com/mcp</code>. Sign in with Skimbly when the app asks.

</details>

<details>
<summary><b>Claude Code</b></summary>
<br>

Make an API key in Skimbly under Settings, API keys, then run:

```bash
claude mcp add --transport http skimbly https://skimbly.com/mcp \
  --header "Authorization: Bearer skm_your_key"
```

</details>

<details>
<summary><b>Cline</b></summary>
<br>

Add the server to <code>cline_mcp_settings.json</code> with your API key. Agents can follow <a href="llms-install.md">llms-install.md</a>.

```json
{
  "mcpServers": {
    "skimbly": {
      "type": "streamableHttp",
      "url": "https://skimbly.com/mcp",
      "headers": { "Authorization": "Bearer skm_your_key" }
    }
  }
}
```

</details>

<details>
<summary><b>Cursor and other MCP apps</b></summary>
<br>

Add the server to your app's MCP settings with your API key as a header:

```json
{
  "mcpServers": {
    "skimbly": {
      "url": "https://skimbly.com/mcp",
      "headers": { "Authorization": "Bearer skm_your_key" }
    }
  }
}
```

</details>

## Things to ask

<table>
  <tr>
    <td width="33%"><img src="assets/ask-scheduled.jpg" alt="Post our launch on Friday at 9 to Instagram and Threads"></td>
    <td width="33%"><img src="assets/ask-week.jpg" alt="What is going out this week?"></td>
    <td width="33%"><img src="assets/ask-stats.jpg" alt="How did yesterday's post do?"></td>
  </tr>
  <tr>
    <td width="33%"><img src="assets/ask-queued.jpg" alt="Fill my queue with five tips from this article"></td>
    <td width="33%"><img src="assets/ask-moved.jpg" alt="Move Tuesday's post to Thursday afternoon"></td>
    <td width="33%"><img src="assets/ask-photo.jpg" alt="Use this photo for the Pinterest one"></td>
  </tr>
</table>

## Tools

| Tool | What it does |
| --- | --- |
| `get_profile` | Your plan, timezone and this month's usage |
| `list_accounts` | Your connected social accounts |
| `connect_account` | A link that opens Skimbly to add an account, so no password is typed in the chat |
| `list_posts` | Posts, newest first, or what is coming up |
| `get_post` | One post with its status, live links and stats per network |
| `create_post` | A draft, a scheduled post, a queued post or one that goes out now |
| `update_post` | Change the text, time, accounts or media of a post |
| `delete_post` | Delete a post from Skimbly |
| `list_tags` | Your tags |
| `list_media` | Images and videos in your Skimbly media |
| `add_media_from_url` | Add an image or video from a public link |
| `add_media_from_chat` | Save an image from the chat, in ChatGPT |
| `upload_media` | An upload box in the chat for photos and videos on your device |

## You stay in charge

<p align="center">
  <img src="assets/rules.jpg" alt="Skimbly checks each post against every network's limits before it goes out" width="620">
</p>

- A post goes out right now, or is deleted, only when you ask for it.
- Every post is checked against each network's limits before it is saved.
- The assistant never sees your network passwords.
- Remove any connected app at any time in Skimbly under Settings.

## Plans

Every plan includes the MCP server and the API. Plans start at $21 a month, with a 7-day free trial and no card needed. See [skimbly.com/pricing](https://skimbly.com/pricing).

## Licence

The text and configuration in this repository are under the [MIT licence](LICENSE). The Skimbly name, logo and the artwork in `assets/` are not: they stay the property of Skimbly and may not be reused without permission.

## Support

Write to [hello@skimbly.com](mailto:hello@skimbly.com) or read the [help pages](https://skimbly.com/help). Listed in the official MCP Registry as `com.skimbly/skimbly`.

<p align="center">
  <a href="https://skimbly.com"><img src="assets/skimbly.png" alt="Skimbly" width="120"></a>
</p>
