<div align="center">

# Tailscale offline mirror

**Official Tailscale 1.104.5 static binaries, mirrored for machines that
can't reach tailscale.com.**

[![Tailscale](https://img.shields.io/badge/Tailscale-1.104.5-blue?style=flat-square)](https://github.com/mara-strikes/tailscale-offline/releases/tag/v1.104.5)
[![Platform](https://img.shields.io/badge/platform-Linux%20amd64%20%2F%20arm64-green?style=flat-square)](#download-and-verify)
[![Status](https://img.shields.io/badge/status-pinned%20mirror-orange?style=flat-square)](#download-and-verify)
[![License](https://img.shields.io/badge/license-all%20rights%20reserved-lightgrey?style=flat-square)](#license)

</div>

A fixed mirror of Tailscale 1.104.5 static Linux archives for machines that
cannot reach the upstream package server. This is not a Tailscale distribution
channel and is not kept current automatically. Use [upstream packages](https://pkgs.tailscale.com/stable/)
when you can.

## Download and verify

| Linux architecture | Archive |
| --- | --- |
| x86-64 (`amd64`) | [`tailscale_1.104.5_amd64.tgz`](https://github.com/mara-strikes/tailscale-offline/releases/tag/v1.104.5) |
| ARM64 (`arm64`) | [`tailscale_1.104.5_arm64.tgz`](https://github.com/mara-strikes/tailscale-offline/releases/tag/v1.104.5) |

Download the archive for your architecture from the [pinned release](https://github.com/mara-strikes/tailscale-offline/releases/tag/v1.104.5).
Verify it against the SHA-256 listed below before copying it to the offline
machine. A mirror digest proves which bytes GitHub serves; compare with
Tailscale’s published checksum independently when you can. Stop on a mismatch.

```text
720cbbccbfc03d8b55df72afc19e5a72e31b0f65934700aa6fa38074d4ad7bf7  tailscale_1.104.5_amd64.tgz
e900b0e6e25023a1e504b2c237ce2a32ea0535e006f8c1a1097a490886493b6c  tailscale_1.104.5_arm64.tgz
```

This repo does not package changes to Tailscale, set up authentication, or
configure a network. For installation and upgrade steps, use the official
[Tailscale documentation](https://tailscale.com/kb/1031/install-linux).

## License

This is an unofficial mirror, not affiliated with or endorsed by
Tailscale Inc. The archives in the release are Tailscale's official
1.104.5 builds, mirrored as published, and they remain under Tailscale's
own license terms. Everything else in this repo (this README and the
docs page) is all rights reserved.
