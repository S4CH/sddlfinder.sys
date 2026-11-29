# sddlfinder.sys

A small Windows kernel-mode (WDM) driver that opens a driver `.inf` file from kernel mode, reads it, and pulls out the `SDDL=` security descriptor string. The idea was to feed that string into `IoCreateDeviceSecure` so a device object gets the access control its INF declares.

It's a 2023 learning project for getting comfortable with the kernel file APIs (`ZwCreateFile`, `ZwQueryInformationFile`, `ZwReadFile`), pool allocation (`ExAllocatePool2`), and `UNICODE_STRING` handling.

## Layout

- `kernelmodedr/findsddlstring.cpp`: `DriverEntry`, plus `GetSDDLStringFromINF()`, which opens the INF, reads it into non-paged pool, and copies out everything between `SDDL=` and the next `\r\n`
- `kernelmodedr/template.cpp`: driver skeleton
- `kernelmodedr/kernelmodedr.inf`, `*.vcxproj`: Visual Studio / WDK project

## Building

Open `kernelmodedr/kernelmodedr.vcxproj` in Visual Studio with the Windows Driver Kit installed, then build for x64. Load it only on a test VM with test signing on (`bcdedit /set testsigning on`), and watch the output in DebugView or WinDbg (`KdPrint`).

Before building, set the INF path in `DriverEntry` (it's hard-coded to a placeholder).

## Known issues

This is a prototype. Don't load it anywhere you care about.

- `ZwQueryInformationFile(..., FileStandardInformation)` gets an 8-byte `LARGE_INTEGER` instead of a `FILE_STANDARD_INFORMATION`, so the size query fails and the driver bails before reading. The fix is to query into `FILE_STANDARD_INFORMATION` and use `EndOfFile`.
- The buffer is searched with `wcsstr` as if it were a NUL-terminated UTF-16 string. INF files are often ANSI, and the buffer isn't terminated, so the search can read past the allocation.
- The INF path is hard-coded, and the device-creation code in `DriverInitialize()` is commented out.

## License

MIT
