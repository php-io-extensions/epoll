# Log

## 2026-12-18

* **Version**: 0.12.1 in `PHP_EPOLL_VERSION` (`php_epoll.h`). No API or behaviour change.
* **Tests**: the checks that `$epfd`, `$fd` and `$events` are in range assert what each integer width does. On 64-bit PHP a value outside the C type throws `ValueError`; on 32-bit PHP every integer fits, so the value reaches the kernel and its answer comes back. The suite passes on 32-bit ARM (`armhf`).
* **CI**: `.github/workflows/apt.yml` asks `php-io-extensions/apt` to build and publish a pushed `v*` tag.

## 2026-12-17

* **Version**: 0.12.0 in `PHP_EPOLL_VERSION` (`php_epoll.h`); `branch-alias` `dev-main` is `0.12.x-dev`. No API or behaviour change.

## 2026-10-28

* **Version**: 0.11.0 in `PHP_EPOLL_VERSION` (`php_epoll.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change; Linux-only, not built on macOS.

## 2026-10-11

* **0.10.6**: define `HAVE_SOCKETS` before including `ext/sockets/php_sockets.h` when the header exists. Debian-family PHP packages build ext/sockets shared and leave the macro undefined, which made the header empty and 0.10.5 fail to compile under PIE (`unknown type name 'php_socket'`, seen on an Ubuntu/Forge box). See [module](/architecture/module.md).
* **Creation**: Bundle created for ext-epoll 0.10.5 from the repository history (f7cd1e5 through 3583976): [module](/architecture/module.md), [functions](/api/functions.md), [constants](/api/constants.md), [build](/runbooks/build.md).
