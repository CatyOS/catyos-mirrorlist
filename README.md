# CatyOS Mirrorlist

Official package repository mirror configuration for CatyOS.

## Repository Channels

- Stable: Production-ready packages for public distribution.
- Testing: Packages undergoing validation before stable promotion.

## Infrastructure

- GitLab Package Registry: Artifact storage.
- Cloudflare Workers: Repository routing.
- Pacman: Native package management.
- GPG: Package and repository database authentication.

## Repository Status

The testing channel is currently active.
The stable channel remains inactive until release validation is complete.

## Configuration

The default mirrorlist is currently configured for testing.
Production installations will use the stable channel.
