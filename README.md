# Insignall for Claude Code and Gemini CLI

Insignall is remote IT support for your own Windows computers. Your AI agent checks a computer's
status, reads its logs and files, and fixes common problems with named operations, such as clearing
temporary files, restarting a service or the print spooler, or repairing the network. For anything
else it runs a command on that computer, with a short purpose.

Nothing changes on a computer until the person at it clicks **Allow** in the Insignall app. Access
lasts up to 4 hours, ends after 1 hour without commands, and the person can end it at any time. Every
action and its purpose is in the Insignall log on that computer.

This plugin connects your agent to the hosted Insignall MCP server. Nothing runs on your machine:
you sign in once with your e-mail.

## Set up

Add the Insignall plugin from the plugin directory of your agent, then sign in to Insignall when your
agent asks. To add a computer, the person at it installs the Insignall app from
[insignall.com](https://insignall.com) and signs in, or you ask your agent for an Insignall link.
The [Insignall guide](https://insignall.com/docs/mcp) shows each step.

## Try it

> Which computers do I have in Insignall? How much free space does drive C: have on the first one?

> The printer on the store computer is stuck. Clear the queue and restart the print spooler.

## Tools

| Tool | What it does |
| --- | --- |
| `insignall_computers` | Lists the Windows computers in your account. |
| `insignall_connect` | Gives a link to add a computer. No password goes through the chat. |
| `insignall_request_access` | Asks the person at the computer to allow changes. |
| `insignall_measures`, `insignall_system_info` | Name, system, disk, memory and CPU. |
| `insignall_processes`, `insignall_services`, `insignall_event_logs` | What runs and what failed. |
| `insignall_network`, `insignall_installed_programs` | Network settings and installed programs. |
| `insignall_list_files`, `insignall_read_file`, `insignall_write_file` | Files on the computer. |
| `insignall_clear_temp`, `insignall_empty_recycle_bin` | Free disk space. |
| `insignall_restart_service`, `insignall_stop_process` | Restart a stuck service or program. |
| `insignall_restart_print_spooler`, `insignall_network_repair` | Fix printing and network problems. |
| `insignall_system_file_check`, `insignall_windows_updates` | Check system files and updates. |
| `insignall_run` | Runs a command, with its purpose, when no named operation applies. |
| `insignall_note_computer`, `insignall_remove_computer`, `insignall_plan` | Notes, account and plan. |

## Links

- [Guide](https://insignall.com/docs/mcp)
- [Privacy](https://insignall.com/privacy)
- [Terms](https://insignall.com/terms)
- [Support](mailto:support@insignall.com)

The files in this repository are under the MIT license. The Insignall service has its own
[terms](https://insignall.com/terms).
