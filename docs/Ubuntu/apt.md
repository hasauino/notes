# APT

## Fix the apt-key deprecation warning

```
Key is stored in legacy trusted.gpg keyring (/etc/apt/trusted.gpg), see the DEPRECATION section in apt-key(8) for details.
```

It appears when a key is in the old shared file, instead of its own file in `/etc/apt/trusted.gpg.d/`.

1. Find the key: `sudo apt-key list`
2. Move it to its own file, using the last 8 characters of its fingerprint:

   ```bash
   sudo apt-key export <LAST_8_CHARS> | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/<name>.gpg
   ```

[Source](https://askubuntu.com/a/1409732/1141857)
