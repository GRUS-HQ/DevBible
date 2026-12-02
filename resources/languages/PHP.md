# PHP

PHP version features and security notes for quick reference. Complements [SECURITY.md](../security/SECURITY.md).

## Index

- [1. PHP 8.6 Highlights](#1-php-86-highlights)
- [2. Security Fixes (November 2026)](#2-security-fixes-november-2026)

## 1. PHP 8.6 Highlights

PHP 8.6.0 was released on 19 November 2026, with changes in syntax, typing, and I/O:

| Feature | Description |
|---------|-------------|
| Partial Function Application | Fix some arguments of a function and get a Closure to fill the remaining ones later |
| `readonly` default values | Readonly properties can now have default values |
| `Time\Duration` | Class to represent durations with nanosecond precision |
| `clamp()` | Function that keeps a value inside a range |
| `Io\Poll` | API to monitor several streams at the same time (used by ReactPHP and AMPHP) |

## 2. Security Fixes (November 2026)

On the same day, the versions 8.5.13, 8.4.28, 8.3.37, and 8.2.36 were released with fixes for 18 vulnerabilities, seven of them critical:

- **phpAfterShell** - a flaw in session storage that can lead to remote code execution under certain conditions.
- **HTTPS scheme bug (CVE-2026-128064)** - a capital `S` in the `HTTPS://` scheme could make functions such as `file_get_contents()` send the first request without TLS. If the server redirected to HTTPS and answered with 200 OK, the application looked normal, but authentication tokens and form data could already have travelled without encryption. The flaw also affected FTPS.

**Action:** install the patch of the corresponding release and restart the PHP-FPM workers.

## See also

- [SECURITY.md](../security/SECURITY.md) - security checklist and recent critical vulnerabilities
- [DOTNET.md](./dotnet/DOTNET.md) - .NET roadmap, EF Core, and performance
- [PYTHON.md](./PYTHON.md) - Python snippets and best practices
