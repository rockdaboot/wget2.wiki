## Improving test setup using libmicrohttpd

The current test suite is written in C.
It uses home-grown HTTP(S) server code with all it's pros and cons.

Switching to a GNU licensed server code has several advantages:
- less maintenance for server code
- no need to write own server code for e.g. HPKP, OCSP, Authentication, ...
- proper separation of projects
- code need for Wget2 testing also improves libmicrohttpd and more projects will benefit from that

Please also see issue https://github.com/rockdaboot/wget2/issues/128
