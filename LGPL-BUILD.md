# LGPL build

This fork builds the same libdovi-enabled libmpv AAR as GCHOfficial/libmpv-android@libdovi,
but without GPL-only parts:

- FFmpeg is configured without --enable-gpl (LGPL v3 or later; version3 is kept for mbedtls).
- mpv is configured with -Dgpl=false (LGPL v2.1 or later).

All other bundled libraries are LGPL or permissively licensed.
This repository is the corresponding source for the binaries built from it.
