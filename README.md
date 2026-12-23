# Ploi for Claude Code

The official [Ploi](https://ploi.io) plugin for Claude Code. It connects Claude to your Ploi account and adds three skills for deploying, setting up sites and patching servers.

You need a Ploi account on the Pro plan or higher.

## Install

Run these in Claude Code:

```text
/plugin marketplace add ploi/claude-plugin
/plugin install ploi@ploi
```

Then run `/mcp`, pick ploi and choose Authenticate. Your browser opens so you can log in to Ploi.

If you added the Ploi MCP server by hand before, remove it with `claude mcp remove ploi`.

## Skills

| Skill | What it does |
| --- | --- |
| `/ploi:deploy example.com` | Deploys a site, follows the deployment and explains the log when it fails |
| `/ploi:setup-site example.com` | Creates a site with its repository, database, `.env` file and SSL certificate |
| `/ploi:security-check` | Lists vulnerabilities and missing updates on your servers and proposes fixes |

You can also ask in your own words, for example "why did the last deployment of example.com fail?" or "which cronjobs run on my production server?".

## What it can access

The plugin has no scripts or hooks. It contains the skills and the address of the Ploi MCP server, `https://ploi.io/api/mcp`. Claude sends its requests to that server after you log in with OAuth.

Claude can then read and change the servers in your Ploi teams. That includes reading and replacing `.env` files, deploying, restarting services and rebooting servers. What Claude reads, secrets in an `.env` file included, becomes part of your conversation. The MCP server has no tools to delete servers, sites or databases.

The skills tell Claude to ask before it reboots a server or replaces a deploy script. Claude Code's own permission prompts decide what actually runs, so keep those on for tools that change something.

See the [privacy policy](https://ploi.io/privacy-policy) and the [terms of service](https://ploi.io/terms-of-service).

## Update

```text
/plugin marketplace update ploi
/plugin update ploi@ploi
```

Claude Code does not update this plugin by itself unless you turn on auto-update for the marketplace under `/plugin`.

## Development

```bash
claude --plugin-dir .
claude plugin validate . --profile directory --strict
```

Raise `version` in `.claude-plugin/plugin.json` with every release. Users keep their old copy when it stays the same.

## Support

Questions go to [ploi.io/contact](https://ploi.io/contact). Report bugs in this plugin in the [issues](https://github.com/ploi/claude-plugin/issues).

## License

[MIT](LICENSE)
