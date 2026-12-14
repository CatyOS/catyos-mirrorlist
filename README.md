# CatyOS Mirrorlist

Official package repository configuration and release
channel management for CatyOS.

<p align="center">
  <a href="https://catyos.github.io/CatyOS-website/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/CatyOS/catyos-packages">Packages</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/CatyOS/catyos-iso">ISO</a>
</p>

## Overview

This repository maintains the official CatyOS package
repository mirrorlists used by Pacman.

It provides a consistent configuration for accessing
CatyOS packages independently of the underlying artifact
storage and repository generation infrastructure.

The mirrorlist connects CatyOS systems to the appropriate
release channel without requiring clients to track
individual repository generations.

## Repository Channels

| Channel | Purpose |
| --- | --- |
| Testing | Package development, integration testing and release validation |
| Stable | Packages intended for public distribution after release validation |

Testing provides access to changes that may not have
completed the full release acceptance process.

Stable is intended for validated releases. Availability
depends on the project's release readiness.

## Repository Architecture

CatyOS separates package storage, repository routing
and client-side package management.

```text
CatyOS Package Build Infrastructure
                |
                v
Signed Repository Generation
                |
                v
GitLab Package Registry
                |
                v
Cloudflare Workers
                |
                v
       Testing / Stable
                |
                v
        CatyOS Mirrorlist
                |
                v
         Pacman Clients
```

| Component | Responsibility |
| --- | --- |
| GitLab Package Registry | Storage and distribution of package artifacts |
| Cloudflare Workers | Repository routing and release channel selection |
| Pacman | Native package installation and system updates |
| GPG | Cryptographic package and repository authentication |
| CatyOS Keyring | Public trust material for package verification |

Repository generations can be published and validated
before being made available through a release channel.

Channel routing is managed independently of the client
mirrorlist. Publishing a new repository generation
does not necessarily require a mirrorlist update.

## Repository Structure

```text
catyos-mirrorlist/
├── README.md
├── catyos-mirrorlist
└── mirrors/
    ├── stable
    └── testing
```

| File | Responsibility |
| --- | --- |
| [`catyos-mirrorlist`](catyos-mirrorlist) | Default repository configuration |
| [`mirrors/testing`](mirrors/testing) | Testing channel configuration |
| [`mirrors/stable`](mirrors/stable) | Stable channel configuration |

The default configuration is maintained according to
the project's release policy.

## System Integration

CatyOS uses the mirrorlist through its native Pacman
configuration.

The mirrorlist is installed at:

```text
/etc/pacman.d/catyos-mirrorlist
```

The corresponding repository configuration includes:

```ini
Include = /etc/pacman.d/catyos-mirrorlist
```

Pacman uses the configured endpoint to retrieve repository
databases and package artifacts.

The mirrorlist does not replace the official Arch Linux
mirror configuration. It provides access to the additional
CatyOS package repository.

Native system updates are managed through Pacman and
the CatyOS System Update application.

## Security and Trust

Mirrorlists define where package artifacts are retrieved.

Authenticity and integrity are established through
the configured repository trust model, cryptographic
signatures and the CatyOS keyring.

Contributors must not:

- Disable package signature verification.
- Introduce unapproved repository endpoints.
- Bypass repository validation.
- Include private signing keys or authentication credentials.
- Activate unvalidated release channels.

Repository promotion and production signing remain
maintainer responsibilities.

## Contributing

Contributions involving repository configuration,
documentation and distribution reliability are welcome.

Changes to repository endpoints or release channel
configuration should be discussed with the maintainers
before implementation.

Submit changes through GitHub Pull Requests and follow
the [CatyOS Contribution Guide](https://github.com/CatyOS/catyos-iso/blob/main/CONTRIBUTING.md).

Report repository configuration issues through the
[GitHub issue tracker](https://github.com/CatyOS/catyos-mirrorlist/issues).

## Related Projects

- [CatyOS ISO](https://github.com/CatyOS/catyos-iso)
- [CatyOS Packages](https://github.com/CatyOS/catyos-packages)
- [Technical Architecture Handbook](https://github.com/CatyOS/catyos-iso/blob/main/allaboutiso.readme)
- [CatyOS Releases](https://gitlab.com/catyos1/releases)
- [CatyOS Website](https://catyos.github.io/CatyOS-website/)

---

Part of the [CatyOS Project](https://github.com/CatyOS).
