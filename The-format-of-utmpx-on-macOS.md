> Refs.
> - https://github.com/libyal/dtformats/blob/main/documentation/Utmp%20login%20records%20format.asciidoc#3-mac-os-x-105-utmpx
> - https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/pututxline.3.html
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

| Offset | Size | Value          | Description  |
|:-------|:-----|:---------------|:-------------|
| 0      | 10   | `"utmpx-1.00"` | Signature    |
| 10     | 286  | -              | Unknown      |
| 296    | 2    | 10 (uint16)    | [Type of login](#type-of-login) |
| 298    | 330  | -              | Unknown      | 

### Record

Each record of `utmpx` file consists of following fields:

| Offset | Size | Value        | Description  |
|:-------|:-----|:-------------|:-------------|
| 0      | 256  | (string)     | User name    |
| 256    | 4    | (uint32)     | Terminal ID  |
| 260    | 32   | (string)     | Terminal name |
| 292    | 4    | (uint32)     | Process ID (PID) |
| 296    | 2    | (uint16)     | [Type of login](#type-of-login) |
| 298    | 2    | (uint16)     | Unknown      |
| 300    | 4    | (int32)      | Timestamp    |
| 304    | 4    | (int32)      | Microseconds |
| 308    | 256  | (string)     | Host name    |
| 564    | 64   | -            | Unknown      |

## Meaning of data 

<a name="type-of-login"></a>
### Type of login

| Value | Identifier      | Description                      |
|:------|:----------------|:---------------------------------|
| 0     | `EMPTY`         | No valid user accounting information. |
| 1     | `RUN_LVL`       | Run level.  Provided for compatibility, not used. |
| 2     | `BOOT_TIME`     | Time of a system boot.           |
| 3     | `OLD_TIME`      | Time before system clock change. |
| 4     | `NEW_TIME`      | Time after system clock change.  |
| 5     | `INIT_PROCESS`  | A process spawned by init(8).    |
| 6     | `LOGIN_PROCESS` | The session leader of a logged-in user. |
| 7     | `USER_PROCESS`  | A user process.                  |
| 8     | `DEAD_PROCESS`  | A session leader exited.         |
| 9     | `ACCOUNTING`    | (Unknown)                        |
| 10    | `SIGNATURE`     | Signature                        |
| 11    | `SHUTDOWN_TIME` | Time of system shutdown (extension to the standards). | 

## Sample program to read this file

```
package main                                                                             

import (
  "encoding/binary"
  "fmt"
  "os"
)

func getString(data []byte, ptr *int, len int) string {
  st := *ptr
  ed := st + len
  *ptr += len
  return string(data[st:ed])
}

func getInt16(data []byte, ptr *int) uint16 {
  len := 2
  st := *ptr
  ed := st + len
  *ptr += len
  return binary.LittleEndian.Uint16(data[st:ed])
}

func getInt32(data []byte, ptr *int) uint16 {
  size := 4
  st := *ptr
  ed := st + size
  *ptr += size
  return binary.LittleEndian.Uint16(data[st:ed])
}

func main() {
  data, err := os.ReadFile("/var/run/utmpx")
  if err != nil {
    panic(err)
  }

  fileSize := len(data)
  fmt.Printf("file size = %d\n", fileSize)

  ptr := 0
  // File Header
  {
    start := ptr
    signature := getString(data, &ptr, 10)
    unknown1 := getString(data, &ptr, 286)
    typeOfLogin := getInt16(data, &ptr)
    unknown2 := getString(data, &ptr, 330)
    fmt.Printf(
      "header (size=%d):\n" +
      "\tsignature=[%s]\n" +
      "\tunknown1=[%s]\n" +
      "\ttypeOfLogin=[%d]\n" +
      "\tunknown2=[%s]\n",
      (ptr - start), signature, unknown1, typeOfLogin, unknown2)
  }

  // Records
  for start := ptr; start < fileSize; start += 628 {
    username := getString(data, &ptr, 256)
    terminalId := getInt32(data, &ptr)
    terminal := getString(data, &ptr, 32)
    processId := getInt32(data, &ptr)
    typeOfLogin := getInt16(data, &ptr)
    unknown1 := getInt16(data, &ptr)
    timestamp := getInt32(data, &ptr)
    microseconds := getInt32(data, &ptr)
    hostname := getString(data, &ptr, 256)
    unknown2 := getString(data, &ptr, 64)
    fmt.Printf(
      "reacord (size=%d):\n" +
      "\tusername=[%s]\n" +
      "\tterminalId=[%d]\n" +
      "\tterminal=[%s]\n" +
      "\tprocessId=[%s]\n" +
      "\ttypeOfLogin=[%d]\n" +
      "\tunknown1=[%d]\n" +
      "\ttimestamp=[%d]\n" +
      "\tmicroseconds=[%d]\n" +
      "\thostname=[%s]\n" +
      "\tunknown2=[%s]\n",
      (ptr - start), username, terminalId, terminal, processId, typeOfLogin,
      unknown1, timestamp, microseconds, hostname, unknown2)
  }
}
```