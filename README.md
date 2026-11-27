rdate
-----

[![Build](https://github.com/njh/rdate/actions/workflows/build.yml/badge.svg)](https://github.com/njh/rdate/actions/workflows/build.yml)

rdate connects to an [RFC 868] time server over a TCP/IP network,
printing the returned time and/or setting the system clock.

A time protocol server is built into most inetd implementations.

This version uses protocol independent socket code - so will work
for IPv4 and IPv6 hosts, but may not compile on older systems.


### Usage

```
rdate [-p] [-s] [-u] [-l] [-a] [-d sec] [-t sec] [-n port] <host> ...
```

Each host on the command line is queried in turn.
If neither `-p` nor `-s` is given, `-p` is assumed.

| Option    | Description                                                                 |
|-----------|-----------------------------------------------------------------------------|
| `-p`      | Print the time returned by the remote machine.                              |
| `-s`      | Set the system time to the first returned time.                             |
| `-a`      | With `-s`, adjust the time gradually, rather than in a big jump.            |
| `-u`      | Use UDP instead of TCP as the transport.                                    |
| `-l`      | Use syslog to output errors (`cron.warning`) and output (`cron.info`).      |
| `-d sec`  | Seconds to add (or remove, if negative) to the retrieved time.              |
| `-t sec`  | Timeout in seconds for every attempt to retrieve the time (default 10, 0 for none). |
| `-n port` | Use a custom port or service name instead of port 37.                       |
| `-h`      | Display usage information.                                                  |

Setting the system time requires root privileges. When the clock is
set in a single jump (without `-a`), the change is recorded in wtmp.

rdate exits with status 0 if at least one host returned the time,
or 1 if none did or the system time could not be set.


### Examples

Print the time on a remote machine:

```
$ rdate timeserver.example.com
rdate: [timeserver.example.com]    Fri Nov 27 10:15:42 2026
```


### Building

From a release tarball:

```
./configure
make
make install
```

When building from a git checkout, autoconf and automake are needed
to generate the `configure` script first:

```
./bootstrap
```


### Limitations

The time protocol has a resolution of one second and no authentication,
so use NTP instead where accurate or secure time synchronisation is needed.


### See also

adjtime(2), gettimeofday(2), inetd(8), wtmp(5)


### License

This version of rdate is free software; you can redistribute it and/or
modify it under the terms of the GNU General Public License as published
by the Free Software Foundation; either version 2 of the License, or
(at your option) any later version. See [COPYING](COPYING) for details.


[RFC 868]: https://www.rfc-editor.org/rfc/rfc868
