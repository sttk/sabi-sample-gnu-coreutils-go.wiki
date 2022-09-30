> Refs.
> - https://github.com/libyal/dtformats/blob/main/documentation/Utmp%20login%20records%20format.asciidoc#3-mac-os-x-105-utmpx
> - https://en.wikipedia.org/wiki/Utmp

## Summary of `utmpx`

`utmpx` is a file which contains informations of logins to the system.
This file records the current status of the system, system boot time, user logins at which terminals, logouts, system events etc. 

This file is located at `/var/run/utmpx` on macOS.

**who** command in gnu coreutils uses this file.

## File format

`utmpx` file consists of: (1) file header (first 628 bytes) and (2) records (628 bytes x record count).

```
  0                   628
  +--------------------+
  | file header        |
  +--------------------+
  | record             |
  +--------------------+
  | ...                |
```

### File header

The file header of `utmpx` file consists of following fields:

| Offset  | Size  | Value          | Description  |
|:--------|:------|:---------------|:-------------|
| `0`     | `10`  | `"utmpx-1.00"` | Signature    |
| `10`    | `286` | -              | Unknown      |
| `296`   | `2`   | `10` (`uint16`)| [Type of login](#type-of-login) |
| `298`   | `330` | -              | Unknown      | 

### Record

Each record of `utmpx` file consists of following fields:

| Offset  | Size  | Value          | Description  |
|:--------|:------|:---------------|:-------------|
| `0`     | `256` | (`string`)     | User name    |
| `256`   | `4`   | (`uint32`)     | Terminal ID  |
| `260`   | `32`  | (`string`)     | Terminal name |
| `292`   | `4`   | (`uint32`)     | Process ID (PID) |
| `296`   | `2`   | (`uint16`)     | [Type of login](#type-of-login) |
| `298`   | `2`   | (`uint16`)     | Unknown      |
| `300`   | `4`   | (`int32`)      | Timestamp    |
| `304`   | `4`   | (`int32`)      | Microseconds |
| `308`   | `256` | (`string`)     | Host name    |
| `564`   | `64`  | -              | Unknown      |

## Meaning of data 

<a name="type-of-login"></a>
### Type of login

## Sample program to read this file