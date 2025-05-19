# Configuration

PushTerm requires minimal setup but offers some configurable options.

## Delay Format

- Use `sXX` to specify seconds (e.g., `s30` for 30 seconds).
- Use `mXX` to specify minutes (e.g., `m5` for 5 minutes).

## Copies to Eject

- Specify how many copies you want the printer to push off after cooldown.

## G-code Modifications

- PushTerm automatically inserts commands at the end of your G-code to perform the push-off safely.
- No extra hardware or complex setup required.

## Customization

You can customize the push-off height or delay logic by modifying the `gcode_modifier.py` file. 

---

For advanced customization, see the source code comments or contact the developer.
