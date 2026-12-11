# Care

Plugin that connects an AI client, such as Grok Bot or Cursor, to [Care](https://getnunubela.com/care/) through Care's official remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

Care is an iPhone app by NUNUBELA. It brings together the Apple Health data you choose and the tags you put on your days. If you separately agree, an AI assistant you connect can **read** that data. It cannot write to Apple Health or change anything in your Care account. AI access is off until you allow it, and you can withdraw it at any time.

## Requirements

- Care on iPhone, signed in with Sign in with Apple.
- Some Apple Health data synced to your Care account.
- An MCP client that supports OAuth sign-in.

## Install

Install **Care** from the plugin marketplace in Grok Bot or Cursor. The plugin adds one remote MCP server:

```json
{
  "mcpServers": {
    "care": {
      "type": "http",
      "url": "https://care.getnunubela.com/mcp"
    }
  }
}
```

You can also add `https://care.getnunubela.com/mcp` as a custom remote MCP server in your client.

There is no API key or client ID to configure. The client registers itself and signs in with OAuth. An unauthenticated request to the server returns `401`.

## Connect

1. In the Care iPhone app, open **Sharing** and turn on **Allow AI Client Access**. Read the consent sheet and tap **Agree and Allow AI Access**.
2. Start connecting Care in your AI client. It opens Care's authorization page.
3. In Care, go to **Sharing** and tap **Connect New Client**. Care shows a one-time 6-digit code. The code works once and expires in 10 minutes.
4. Enter the code on the authorization page and approve.

Reads by a connected client appear in Care's Access Log.

## Disconnect

- **Disconnect** on one assistant in Care's Sharing tab signs only that assistant out.
- Turning **Allow AI Client Access** off withdraws your AI consent and signs every assistant out.
- You can also remove the plugin or connector in your AI client.

## Tools

All tools are read-only:

- `get_body_metrics`
- `get_daily_summary`
- `get_heart_rate`
- `get_sleep`
- `get_tags`
- `get_workouts`
- `list_available_types`

The hosted server is the source of truth for tool schemas.

## Privacy and terms

When you connect an assistant, the data it reads is sent to the company behind that assistant, and that company's privacy policy and terms then govern its copy.

- Privacy Policy: https://care.getnunubela.com/privacy
- Terms of Service: https://care.getnunubela.com/terms
- Support: https://care.getnunubela.com/support
- Contact: care@getnunubela.com

Operator: NEBULA ERA LIMITED (Hong Kong).

## Notes for reviewers

- There is no demo account and no password. Care signs in with Sign in with Apple only.
- To see the app without an account, open Care on iPhone and tap **Explore with Sample Data** on the welcome screen. Today, Insights, Sharing and Settings run on built-in sample data; nothing is read from Apple Health, stored or sent. Sample-data mode connects nothing: the connect code it shows is a sample, and the clients in its list are sample data.
- A real connection needs the Care app on an iPhone, a Sign in with Apple account with synced Apple Health data, and the steps under **Connect** above.
- The server may sleep when idle, so the first request after a pause can be slow.
- Questions: care@getnunubela.com

## License

[MIT](LICENSE). Copyright (c) 2026 NEBULA ERA LIMITED.

This repository contains only the plugin packaging (manifest, MCP configuration, README, license and logo). It does not contain Care's app or server source code.
