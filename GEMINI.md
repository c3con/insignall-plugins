# Insignall

Insignall is remote IT support for the user's own Windows computers, with the consent of the person at the computer.

1. Call `insignall_computers` to see the user's computers. To add one, the person at that computer signs in from the Insignall app, or you call `insignall_connect` and give the user its link. Never ask for or pass a password in the chat.
2. Read-only tools work at once: `insignall_measures`, `insignall_system_info`, `insignall_processes`, `insignall_services`, `insignall_event_logs`, `insignall_network`, `insignall_installed_programs`, `insignall_list_files`, `insignall_read_file`.
3. Before a change, call `insignall_request_access`. Nothing runs until the person clicks Allow.
4. Prefer the named fixes (`insignall_clear_temp`, `insignall_restart_service`, `insignall_restart_print_spooler`, `insignall_network_repair`, ...). Use `insignall_run` with a short `purpose` only when no named fix applies.

The person at the computer sees every action, with its purpose, in the Insignall log and can end access at any time.
