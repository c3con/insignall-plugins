# Insignall for Claude Code and Gemini CLI

Insignall lets your AI agent use a Windows computer: run commands in its terminal, read and write files,
and check disk, memory and CPU. The person at that computer opens the Insignall app, gives you the
9-digit number and the password shown in its window, and allows each session. They see every action
in the Insignall log and can stop it at any time.

This repository connects your agent to the hosted Insignall MCP server, `https://mcp.insignall.com/mcp`
(Streamable HTTP, OAuth 2.1). Nothing runs on your machine: you sign in once with your e-mail.

## Claude Code

```
claude plugin marketplace add insignall/insignall-plugins
claude plugin install insignall@insignall
```

Then run `/mcp`, choose `insignall` and sign in. Or, without the plugin:

```
claude mcp add --transport http insignall https://mcp.insignall.com/mcp
```

## Gemini CLI

```
gemini extensions install https://github.com/insignall/insignall-plugins
```

Then run `/mcp auth insignall`.

## Try it

> Connect to computer 482 913 077 with Insignall, password 1234 5678. Then tell me the computer's name
> and how much free space drive C: has.

## Tools

| Tool | What it does |
| --- | --- |
| `insignall_connect` | Adds a computer with its number and password. |
| `insignall_computers` | Lists the computers the account can use. |
| `insignall_request_access` | Asks the person at the computer to allow commands and files in this session. |
| `insignall_run` | Runs a command and returns the exit code and output. |
| `insignall_list_files` | Lists the files and folders in a folder. |
| `insignall_read_file` | Reads a text file. |
| `insignall_write_file` | Writes a text file. |
| `insignall_measures` | Name, system, disk, memory, CPU and the access the person gave. |
| `insignall_remove_computer` | Removes a computer from the account. |
| `insignall_plan` | The account's plan, computer limit and usage. |

## Links

- Guide: https://insignall.com/docs/mcp
- Privacy: https://insignall.com/privacy
- Terms: https://insignall.com/terms
- Support: support@insignall.com

The files in this repository are under the MIT license. The Insignall service has its own
[terms](https://insignall.com/terms).
