<!--
Copyright (C) Daniel Stenberg, <daniel@haxx.se>, et al.

SPDX-License-Identifier: curl
-->

# [![curl logo](https://curl.se/logo/curl-logo.svg)](https://curl.se/)

curl is a command-line tool for transferring data from or to a server using
URLs. It supports these protocols: DICT, FILE, FTP, FTPS, GOPHER, GOPHERS,
HTTP, HTTPS, IMAP, IMAPS, LDAP, LDAPS, MQTT, MQTTS, POP3, POP3S, RTSP, SCP,
SFTP, SMB, SMBS, SMTP, SMTPS, TELNET, TFTP, WS and WSS.

Learn how to use curl by reading [the
man page](https://curl.se/docs/manpage.html) or [everything
curl](https://everything.curl.dev/).

Find out how to install curl by reading [the INSTALL
document](https://curl.se/docs/install.html).

libcurl is the library curl is using to do its job. It is readily available to
be used by your software. Read [the libcurl
man page](https://curl.se/libcurl/c/libcurl.html) to learn how.

## Purpose

This fork is designed to work with Windows XP. I used and recommend Visual Studio 2010 to build it

## Open Source

curl is Open Source and is distributed under an MIT-like
[license](https://curl.se/docs/copyright.html).

## Contact

Contact us on a suitable [mailing list](https://curl.se/mail/) or
use GitHub [issues](https://github.com/curl/curl/issues)/
[pull requests](https://github.com/curl/curl/pulls)/
[discussions](https://github.com/curl/curl/discussions).

All contributors to the project are listed in [the THANKS
document](https://curl.se/docs/thanks.html).

## Commercial support

For commercial support, maybe private and dedicated help with your problems or
applications using (lib)curl visit [the support page](https://curl.se/support.html).

## Website

Visit the [curl website](https://curl.se/) for the latest news and downloads.

## Source code

Download the latest source from the Git server:

    git clone https://github.com/curl/curl

## Binaries

curl.exe, libcurl.dll, and libcurl.lib were built with Visual Studio 2010 and copied to the bin folder

## WolfSSL
This fork is set up to use wolfSSL 5.9.1 and tested to work with it. These must be defined in the preprocessor for the "libcurl_object" project in addition to the wolfSSL project

WOLFSSL_NO_ASYNC_IO
<br>WOLFSSL_TLS13_SHA512
<br>WOLFSSL_SHA384
<br>WOLFSSL_SHA512
<br>WOLFSSL_SHA3
<br>FP_MAX_BITS=8192
<br>HAVE_CURL
<br>HAVE_ECC
<br>USE_ECDSA_KEYSZ_HASH_ALGO
<br>HAVE_ECC_SECPR2
<br>HAVE_ECC_SECPR3
<br>HAVE_CURVE25519
<br>HAVE_ED25519
<br>OPENSSL_EXTRA
<br>HAVE_FFDHE
<br>WOLFSSL_ALT_CERT_CHAINS
<br>HAVE_SNI

## Screenshot

![curl.exe running on Windows XP x64](docs/images/libcurl_8_20_0_wolfssl_5_9_1_windows_xp_x64.webp)

## Security problems

Report suspected security problems
[privately](https://curl.se/dev/vuln-disclosure.html) and not in public.

## Backers

Thank you to all our backers :pray: [Become a backer](https://opencollective.com/curl#section-contribute).

## Sponsors

Support this project by becoming a [sponsor](https://curl.se/sponsors.html).
