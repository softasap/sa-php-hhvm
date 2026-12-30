# ⛔ DISCONTINUED / OBSOLETE — do not use

> **This role is considered discontinued by the owner (2026-12-29) and is kept
> for reference only.** It installs HHVM as a FastCGI **PHP** execution engine
> (`hhvm-fastcgi` package, `/etc/hhvm/server.ini` socket config, hhvm symlinked
> as a `php`-style CLI). That purpose is dead upstream and the tool is
> uninstallable on any currently supported platform. Migrate PHP sites to
> `sa-php-fpm` / `sa-php-apache` (PHP-FPM) instead.

## Why (verified live 2026-12-30)

| # | Question | Probe | Result |
|---|----------|-------|--------|
| 1 | Does HHVM still run PHP? | hhvm.com blog | **No.** "Ending PHP Support" (2018-09-12) — HHVM ≥4.0 runs only Hack. Last PHP-capable line is 3.30 LTS, **unsupported since Nov 2019** per HHVM's own docs |
| 2 | Is HHVM still released? | hhvm.com/blog | **No.** "Project Update and OSS Support Changes" (2023-10-27): official releases stopped; last release HHVM 4.172 (Nov 2022) |
| 3 | Is the official package repo alive? | `https://dl.hhvm.com` TLS handshake | **TLS certificate expired 2026-09-26** — `apt` fails against the repo on any current distro; repo content frozen since ~2022 |
| 4 | What does the repo publish now? | dl.hhvm.com dists listings | Ubuntu suites precise→jammy (no noble 24.04); Debian wheezy→bullseye (no bookworm/trixie). **jammy's Packages index is literally 0 bytes** (Aug 2022 placeholder). Real packages only for EOL distros (bionic et al.), and **`hhvm-fastcgi` (this role's package) is absent from all of them** |
| 5 | Are the PHP-capable 3.30 LTS packages installable? | dl.hhvm.com `-lts-3.30` suites | Published only for Ubuntu precise→cosmic (all EOL, 18.10 and older), behind the expired-TLS repo — not installable |
| 6 | Distro fallback: Ubuntu 24.04 / Debian 13 | Launchpad API / sources.debian.org | Ubuntu archive last shipped hhvm 3.24.7 in **disco (2018)** — nothing in jammy/noble. Debian: no hhvm source package in trixie/bookworm |
| 7 | Distro fallback: Rocky 9 / Alpine 3.19 | EL repos / pkgs.alpinelinux.org | HHVM never shipped for EL; **no hhvm package in Alpine 3.19** |

**Verdict:** the role's documented purpose (PHP-on-HHVM) died with HHVM 4.0,
and even the successor Hack-only runtime cannot be installed anywhere on the
supported matrix (noble/trixie/alpine/rocky: nothing at all; jammy: empty
index; the only populated suites serve EOL distros through a repo whose TLS
cert has expired). Nothing to convert.

**What a hypothetical Hack-runtime conversion would have looked like:** if
HHVM were still released, a "modern" sa-php-hhvm would instead add the
dl.hhvm.com apt repo for the distro suite, install the `hhvm` package, and
manage `server.ini`/`/etc/systemd/system/hhvm.service` for serving Hack code
over FastCGI — with Composer/.hhconfig Hack tooling replacing the PHP
workflows, and the PHP sites this role was built for left unmigrated (Hack
runs no PHP since 4.0). That role would share only the name with this one,
which is why no conversion was attempted.

---

sa-php-hhvm
===========

[![Build Status](https://travis-ci.org/softasap/sa-php-hhvm.svg?branch=master)](https://travis-ci.org/softasap/sa-php-hhvm)


Basic role for facebook hhvm implementation of the php language processor


Example of usage:

Simple

```YAML

     - {
         role: "sa-php-hhvm"
       }


```



Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa-php-fpm` role using the command


`
   ansible-galaxy install softasap.sa-php-fpm
`

the role will be available in the folder `library/softasap.sa-php-fpm`
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-php-fpm"
       }

```




Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html


