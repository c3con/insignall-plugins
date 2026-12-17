# Insignall

Insignall lets you use a computer that runs the Insignall app: its terminal, its files and its system status.

1. Ask the user for the computer's 9-digit Insignall number and its password. The person at that computer reads them in the Insignall window.
2. Call `insignall_connect` with them. Then call `insignall_request_access`: the person at the computer allows or refuses.
3. Use `insignall_run`, `insignall_read_file`, `insignall_write_file`, `insignall_list_files` and `insignall_measures`.

The person at the computer sees every call in the Insignall log and can stop the session at any time.
Sign in once with your e-mail when the CLI asks.
