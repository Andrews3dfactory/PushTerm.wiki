# Troubleshooting

## Common Issues

### Modified G-code does not work as expected

- Double-check that you typed the correct filename.
- Verify the cooldown delay format (`sXX` or `mXX`).
- Make sure your printer model matches or is compatible with PushTerm (designed for Bambu Lab X1 Carbon).

### Printer nozzle damaged during push-off

- Always ensure you set a cooldown delay to let the printer cool before push-off.
- PushTerm uses toolhead movement, not nozzle contact, but improper G-code or hardware differences may cause issues.
- Test on non-critical prints first.

### Python errors on launch

- Confirm you have Python 3.x installed.
- Run `python --version` to check your Python version.
- Ensure you run `launcher.py` from the correct directory.

---

Still having trouble? Open an issue on GitHub or contact Andrew’s 3D Factory support.
