![Laravel Rust GDPR Children](banners/laravel-rust-gdpr-children.png)

# Laravel Rust GDPR Children

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-rust-gdpr-children?style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-gdpr-children/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-rust-gdpr-children/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-gdpr-children/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-rust-gdpr-children?style=flat-square)](LICENSE.md)

GDPR children's consent (Art. 8) for [Laravel for Rust](https://laravel.com/rust): keep the age from age checks that expire (never the document, selfie or birth date, Art. 5(1)(c)), apply the age of digital consent of each member state (16 by default, 13 to 16 by country), require a verified guardian link below it (Art. 8(1) and (2)), treat users with no age result as children when the service is likely used by them, allow profiling only for reliably verified adults (DSA Art. 28(2)), and guard adult-only routes with `EnsureVerifiedAdult`.

Rust port of [jeffersongoncalves/laravel-gdpr-children](https://github.com/jeffersongoncalves/laravel-gdpr-children).

> Laravel for Rust is in beta (0.x). This crate follows it and may break with it until 1.0.
>
> This crate gives you tooling. It does not make you compliant on its own. Check the current national consent ages before relying on the built-in table.

## Installation

```toml
[dependencies]
laravel-rust-gdpr-children = { git = "https://github.com/jeffersongoncalves/laravel-rust-gdpr-children" }
```

```rust
providers.add(laravel_rust_gdpr_children::GdprChildrenServiceProvider); // migration + gdpr:children
```

| Env | Default | |
|---|---|---|
| `GDPR_CHILDREN_CONSENT_AGE` | `16` | When the country is unknown or not in the table |
| `GDPR_CHILDREN_LIKELY_ACCESS` | `true` | Users with no age result count as children where it matters |
| `GDPR_CHILDREN_VERIFY_URL` | | Where `EnsureVerifiedAdult` redirects; unset = 403 |

Reliable methods, validity per method and the per-country table live in `ChildrenConfig` (`config.section_mut::<ChildrenConfig>()`). Self-declaration never counts as reliable.

## Usage

```rust
use laravel_rust_gdpr_children::{self as children, AssuranceMethod};
use laravel_rust_privacy::Subject;

let ana = Subject::new("User", 1);
children::assure(&ana, 14, AssuranceMethod::Document, Some("idnow")).await?; // the age, not the document
children::age(Some(&ana)).await?;                       // Some(14): reliable results win, youngest counts
children::consent_age(Some("PT"));                      // 13
children::below_consent_age(Some(&ana), Some("DE")).await?;
children::needs_parental_consent(&ana, None).await?;    // below consent age, no verified guardian

let mut link = children::link(&ana, &mom, Some("mother"), false).await?;
link.verify().await?;                                   // reasonable efforts (Art. 8(2))
children::can_consent(Some(&ana), None).await?;         // true now
children::allows_profiling(Some(&ana)).await?;          // only reliably verified adults
children::missing_parental_consent().await?;
```

```rust
route.get("/adults", handler).middleware(EnsureVerifiedAdult::<User>::new());
```

```bash
your-app gdpr:children          # fails while anyone lacks parental authorisation
your-app gdpr:children --json
```

## Errors

Every function returns `laravel::Result`: an age over 130 is an error. Differences from the PHP package: subjects are `Subject` values (type + id) instead of models; there is no Blade directive (call `allows_profiling`).

## Testing

```bash
cargo test
```

On Windows, run the database tests in Docker (`rust:1`); SQLite paths on `D:\` trip the test database.

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
