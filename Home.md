# Wget2 Introduction

The development of Wget2 started and everybody is invited to contribute, test,
discuss, etc.<br>
The codebase is hosted in the 'wget2' branch of wget's git repository, on
Gitlab and on Github - all will be regularly synced.

  [Wget2 on Savannah](https://savannah.gnu.org/git/?group=wget) (currently just has wget infos)

  [Wget2 on Gitlab](https://gitlab.com/rockdaboot/wget2)

  [Wget2 on Github](https://github.com/rockdaboot/wget2)

The idea is to have a fresh and maintainable codebase with features like
multithreaded downloads, HTTP2, OCSP, HSTS, Metalink, IDNA2008, Public Suffix
List, Multi-Proxies, Sitemaps, Atom/RSS Feeds, compression (gzip, deflate,
lzma, bzip2), support for local filenames, etc.<br>
Some of these feature have been built into Wget in the meantime, but some
other are really hard to implement into the old codebase.

Most of the functionality is exposed via library API (libwget), to allow
external programs make use of it. E.g. have a look at
`examples/print_css_urls.c` - just a few lines of C to parse and print out all
URLs from a CSS file.

Wget2 will stay as an own executable separate from Wget.<br>
So you can install and test Wget2 without endangering your existing architecture and
scripts.

## What is missing

- FTP(S) support
- WARC support
- Several Wget options are missing.
- API documentation incomplete

## New options

    --force-css         Treat input file as CSS. (default: off)
    --force-sitemap     Treat input file as Sitemap. (default: off)
    --force-atom        Treat input file as Atom Feed. (default: off)
    --force-rss         Treat input file as RSS Feed. (default: off)
    --force-metalink    Treat input file as Metalink. (default: off)
    --metalink          Parse and follow metalink files and don't save them (default: on)
    --max-threads       Max. concurrent download threads. (default: 5)
    --gnutls-options    Custom GnuTLS priority string. Interferes with --secure-protocol. (default: none)
    --ocsp-stapling     Use OCSP stapling to verify the server's certificate. (default: on)
    --ocsp              Use OCSP server access to verify server's certificate. (default: on)
    --ocsp-file         Set file for OCSP chaching. (default: .wget_ocsp)
    --http2             Use HTTP/2 protocol if possible. (default: on)
    --input-encoding    Character encoding of the file contents read with --input-file. (default: local encoding)
    --cookie-suffixes   Load public suffixes from file. They prevent 'supercookie' vulnerabilities.
    --chunk-size        Download large files in multithreaded chunks. (default: 0 (=off))
                        Example: wget --chunk-size=1M
    --check-hostname    Check the server's certificate's hostname. (default: on)
    --dns-caching       Caching of domain name lookups. (default: on)
    --http-proxy        Set HTTP proxy/proxies, overriding environment variables.
    --https-proxy       Set HTTPS proxy/proxies, overriding environment variables.
    --input-encoding    Character encoding of the file contents read with --input-file. (default: local encoding)
    --tcp-fastopen      Enable TCP Fast Open (TFO). (default: on)
    --robots            Respect robots.txt standard for recursive downloads. (default: on)
    --random-file       File to be used as source of random data.
    --fsync-policy      Use fsync() to wait for data being written to the pysical layer. (default: off)
    --tls-resume        Enable TLS Session Resumption. (default: on)
    --tls-session-file  Set file for TLS Session caching. (default: ~/.wget-session)
    --tls-false-start   Enable TLS False Start (needs GnuTLS 3.5+). (default: on)
    --cut-url-get-vars  Cut HTTP GET vars from URLs. (default: off)
    --cut-file-get-vars Cut HTTP GET vars from file names. (default: off)

## Different behavior of Wget2
- new 'include' statement for config files, e.g. to load /etc/wget/conf.d/*.conf
- --input-file - (reading URLs from stdin) starts downloading with the first
  URL to allow slow URL generators feed Wget2
- check HTTP 'ETag' to avoid parsing doublettes
- use HTTP 'Accept-Encoding': gzip, deflate, lzma, bzip2, br
- CLI string options can be set to NULL by prepending a --no-, e.g. --no-user-agent
- boolean CLI options can all be set to true or false
- $WGETRC is not read so far

## Differing CLI options Wget/Wget2

Option|Wget|Wget2|Comment
------|----|-----|-------
--accept-regex|✓||
--ask-password|✓||
--auth-no-challenge|✓||
--background|✓||
--body-data|✓||
--body-file|✓||
--check-hostname||✓|
--chunk-size||✓|
--config|✓|✓|Same as --config-file, for compatibilty with Wget1.x
--config-file||✓|
--convert-file-only|✓||
--cookie-suffixes||✓|
--dns-caching||✓|
--exclude-directories|✓||
--egd-file|✓|✓|A Noop for compatibility (GnuTLS can be compiled/configured to use EGD)
--follow-ftp|✓||
--metalink||✓|
--force-atom||✓|
--force-css||✓|
--force-metalink||✓|
--force-rss||✓|
--force-sitemap||✓|
--ftp-password|✓||
--ftps-clear-data-connection|✓||
--ftps-fallback-to-ftp|✓||
--ftps-implicit|✓||
--ftps-resume-ssl|✓||
--ftp-user|✓||
--glob|✓||
--header|✓||
--gnutls-options||✓|
--http2||✓|
--http-proxy||✓|
--https-proxy||✓|
--if-modified-since|✓||Wget2 uses If-Modified-Since when timestamping is turned on
--ignore-length|✓||
--include-directories|✓||
--input-encoding||✓|
--input-metalink|✓|(✓)|Wget2 uses a combination of --input-file and --force-metalink
--limit-rate|✓||For Wget2 use a bandwidth limiter like trickle
--metalink-over-http|✓||Wget2 does this automatically
--method|✓||
--max-threads||✓|
--netrc-file||✓|Mainly for test code usage to test .netrc files
--ocsp||✓|
--ocsp-file||✓|
--ocsp-stapling||✓|
--passive-ftp|✓||
--preferred-location|✓||Wget2 respects priorities and order of locations
--preserve-permissions|✓||
--proxy-password|✓||
--proxy-user|✓||
--random-file||✓|
--regex-type|✓||
--rejected-log|✓||
--reject-regex|✓||
--relative|✓||
--remove-listing|✓||
--report-speed|✓||
--retr-symlinks|✓||
--retry-connrefused|✓||
--robots||✓|Wget1.x has a robots command but no option, -e robots=1 does the job
--show-progress|✓||
--start-pos|✓||
--tcp-fastopen||✓|
--unlink|✓||
--warc-cdx|✓||
--warc-compression|✓||
--warc-dedup|✓||
--warc-digests|✓||
--warc-file|✓||
--warc-header|✓||
--warc-keep-log|✓||
--warc-max-size|✓||
--warc-tempdir|✓||
