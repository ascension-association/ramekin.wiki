When a device misbehaves and you want someone else to look, `ramekin support` collects what they'll need into one file (from Ramekin 0.4.4):

```sh
ramekin support kitchen-01
# wrote ramekin-support-kitchen-01-20261214-161500.tar.gz (6 files)
```

The file holds the device's status (releases, app status, firmware, resources), its settings, its processes and its recent logs, with a `README.txt` saying what's in it. Anything the device couldn't provide is listed in `errors.txt`.

## What's hidden

By default IP addresses, MAC addresses and site names are replaced with pseudonyms such as `ip4-3fa91c`, `mac-0b72d4` and `site-c19e02`. The same value has the same pseudonym throughout the file, so patterns still show (the same device reconnecting, the same site failing), but the pseudonyms change with every file, so they can't be matched across files or worked out by guessing. Infrastructure names that help explain update and clock problems, such as `github.com` and `ntp.org`, are kept.

Secrets in the settings (tokens, keys, passwords, including `KEY=value` environment variables) are always hidden.

Names people typed, such as a name someone gave a device, aren't recognized. **Read the files before you share them.**

`--no-redact` keeps addresses and site names as the device logged them, for when you're looking yourself. Secrets stay hidden.
