# Firewall Policy

## Default State

- Internet access is disabled.
- Communication between internal RFC1918 networks is permitted.
- Internet access is enabled only during maintenance windows.

## Temporary Internet Access

When updates or software downloads are required:

1. Enable the "Temporary Internet Access" rule.
2. Apply firewall changes.
3. Perform updates.
4. Disable the rule.
5. Apply firewall changes.