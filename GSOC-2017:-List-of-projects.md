## Design and implementation of a test suite using libmicrohttpd.

The current test suite is written in C.
It uses home-grown HTTP(S) server code with all it's pros and cons.

Switching to a GNU licensed server code has several advantages:
- less maintenance for server code
- no need to write own server code for e.g. HTTP/2, HPKP, OCSP, Authentication, ...
- proper separation of projects
- code need for Wget2 testing also improves libmicrohttpd and more projects will benefit from that

Please also see issue https://github.com/rockdaboot/wget2/issues/128

**Skills:** C, HTTP (Server & Client), Multi-threading

**Difficulty:** Medium

**Possible mentors:** Christian Grothoff, Darshit Shah, Giuseppe Scrivano, Tim Rühsen


***
## Design and implementation of a framework for plugins

Plugins (*.so files on *nix) may be used to customize Wget's operation.

Examples:
- Post-scan: decide if scanned URLs should be downloaded or not
- Post-scan: modify scanned URLs before putting into download queue
- Post-download: decide if a downloaded file should be scanned or not
- Post-download: decide if a downloaded file should be saved or not
- Post-download: process a downloaded file (adding URLs to the download queue)
- Post-download: writing statistics
- Pre-download: Add custom headers, modify existing headers

References
https://savannah.gnu.org/bugs/index.php?45803
https://github.com/rockdaboot/wget2/issues/80

**Skills:** C, API Design, Multi-threading

**Difficulty:** Medium

**Possible mentors:** Darshit Shah, Giuseppe Scrivano, Tim Rühsen

