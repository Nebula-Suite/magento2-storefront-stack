# Changelog

All notable changes to this package are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versions move in **lockstep** across every package in the NFT stack — see
`okf/decisions/versioning.md` in the monorepo.

## [Unreleased]

First release. The metapackage and install entrypoint for the NFT storefront.

### Added

- **One-command install.** `composer require nebula/magento2-nft-stack` pulls the whole storefront:
  `nebula/magento2-layout-strip`, `nebula/magento2-nft-core`,
  `nebula/magento2-theme-frontend-nft` and `nebula/magento2-checkout`.
  `nebula/magento2-csp-utilities` arrives transitively through `nft-core`. This package contains no code
  of its own.
- `nebula/magento2-checkout` joined the stack after the native checkout was extracted from the theme into
  a standalone module, so a fresh install still gets a checkout without asking for one.
- Repository hygiene files (README, CHANGELOG, `.editorconfig`, `.gitignore`, LICENSE, SECURITY.md).

### Changed

- Requirements on the other stack packages are pinned to `^1.0` rather than `*`, so a lockstep release
  cannot resolve a next-major sibling against this one. See `okf/decisions/versioning.md`.

### Not included

These are deliberately optional add-ons and are **not** installed by the metapackage:
`nebula/magento2-checkout-storeinfo`, `nebula/magento2-checkout-skin-shopify`, and the StoreInfo and
payment-icon packages.

[Unreleased]: https://github.com/Siteation/nebula-frontend/commits/main
