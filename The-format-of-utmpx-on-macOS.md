> Refs.
> - https://github.com/libyal/dtformats/blob/main/documentation/Utmp%20login%20records%20format.asciidoc#3-mac-os-x-105-utmpx
> - https://en.wikipedia.org/wiki/Utmp

## Summary of `utmpx`

`utmpx` is a file which contains informations of logins to the system.
This file records the current status of the system, system boot time, user logins at which terminals, logouts, system events etc. 

This file is located at `/var/run/utmpx` on macOS.

**who** command in gnu coreutils uses this file.

## File format

`utmpx` file consists of: (1) file header (first 628 bytes) and (2) records (628 byte x record count).

```
  0                   628
  +--------------------+
  | file header        |
  +--------------------+
  | record             |
  +--------------------+
  | ...                |
```

### Header

### Record


## Sample program to read this file