# PHP

PHP version features and security notes for quick reference. Complements [SECURITY.md](../security/SECURITY.md).

## Index

- [1. PHP 8.6 Highlights](#1-php-86-highlights)
- [2. Security Fixes (November 2026)](#2-security-fixes-november-2026)
- [3. Security Fixes (December 2026)](#3-security-fixes-december-2026)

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

## 3. Security Fixes (December 2026)

On 17 December 2026, PHP released 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1. The update fixes 15 vulnerabilities across all supported branches: five critical, three high and seven moderate.

Critical issues:

- **Shell escaping bypass with legacy charsets (CVE-2026-128988)** - data passed to `escapeshellcmd()` or the fifth argument of `mail()` under GBK, GB18030, Big5 or Shift_JIS can allow command injection. The reported trigger does not apply when PHP and the shell use C or UTF-8 locales.
- **SQL injection with gb18030 in MySQLnd (CVE-2026-151070)** - affects `mysqli_real_escape_string()`, `PDO::quote()` and emulated `PDO_MySQL` prepared statements. This issue was reportedly exploited in the wild.
- **mod_php memory corruption (CVE-2026-151113, CVE-2026-150630)** - use-after-free during internal redirects and memory corruption after an aborted include. PHP-FPM and PHP-CGI are not affected.
- **OPcache JIT memory corruption (CVE-2026-150691)** - requires the JIT compiler, which is disabled by default.

High severity issues include temporary files from aborted requests filling the disk (CVE-2024-8928) and a denial of service in `DateTimeZone::getTransitions()` (CVE-2026-150739).

**Action:** upgrade to the patched release for your branch and restart the PHP-FPM workers. PHP 8.2 reaches end of security support on 31 December 2026, so plan the migration to a supported branch.

Sources: [PHP 8 ChangeLog](https://www.php.net/ChangeLog-8.php), [PHP security advisories](https://github.com/php/php-src/security/advisories), [Patchstack analysis](https://patchstack.com/articles/php-8-6-1-security-release-15-vulnerabilities-default-wordpress-sites-not-exposed/).

## See also

- [SECURITY.md](../security/SECURITY.md) - security checklist and recent critical vulnerabilities
- [DOTNET.md](./dotnet/DOTNET.md) - .NET roadmap, EF Core, and performance
- [PYTHON.md](./PYTHON.md) - Python snippets and best practices
