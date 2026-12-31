# WhereWeSave for Claude

WhereWeSave keeps the posts and links you save from any app in tabs you name, like chats, with your own notes on them. It runs on Android, iPhone and Chrome. This plugin lets Claude look through your library, so you can ask where something went in your own words.

## Try asking

- "Where's that pasta I wrote capers on?"
- "What is in my Lisbon trip tab?"
- "Did I already save this link?"
- "Save this article to Reel ideas."
- "Add a note to the tram post: go before 8."

## Set up

1. Get WhereWeSave at [wherewesave.com](https://wherewesave.com) and sign in, so your saves are in your account.
2. Install the plugin. In Claude Code you can also install it from this repo:

   ```
   claude plugin marketplace add Adhikram/wherewesave-plugin
   claude plugin install wherewesave@wherewesave-plugin
   ```
3. Connect: Claude opens a wherewesave.com page. Sign in and allow it. In Claude Code, start this with `/mcp`.

Connecting an assistant is planned as a WhereWeSave Pro feature. Pro is not on sale yet, and right now any account can connect.

## What Claude can and cannot do

| Can | Cannot |
|---|---|
| Search your saves and notes | Open the post itself or read its full caption |
| List your tabs and open one | Make, rename or delete a tab |
| Save a link to a tab, after you say yes | Move or delete a save |
| Add a note, after you say yes | Change or delete a note |

Answers hold up to 20 results. Pictures and files you saved stay on your phone or in your Google Drive.

## What is inside

- **A connection** to `https://mcp.wherewesave.com/mcp`, WhereWeSave's own server. You sign in on wherewesave.com, so Claude never sees your password.
- **One skill, `wherewesave-library`**, that tells Claude how to search well and to ask before it saves.

There are no hooks and no scripts.

## Your data

- The saves and notes Claude reads go to Anthropic as part of your chat.
- To stop access, disconnect Claude in the WhereWeSave app or extension.
- [Privacy policy](https://wherewesave.com/privacy.html)

## Help

Write to support@wherewesave.com, or open an issue here. Issues are public, so leave private links out.

MIT license for the files in this repo. The WhereWeSave app and server are not part of it.
