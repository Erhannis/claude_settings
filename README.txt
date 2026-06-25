settings.json has settings to:
* prevent auto-removal of old claude sessions
* enable sandbox by default
* make the interface emit a terminal bell sound when Claude Code finishes a response or asks a question or requires permission.

Add `add_to_bashrc` to .bashrc to set the env variable pointing to the current tty, for bell notification.
