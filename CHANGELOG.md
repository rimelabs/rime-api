# Changelog

## [0.6.0](https://github.com/rimelabs/rime-api/compare/v0.5.0...v0.6.0) (2026-12-16)


### ⚠ BREAKING CHANGES

* **api:** The text-to-speech WebSocket refuses credentials in `config`. The AsyncAPI `config` message no longer has `authorization` or `license`, and a `config` that sets them closes the connection with code 1008. Send credentials in the `Authorization` header of the upgrade request. Word timestamp offsets now start from the audio as delivered and scale with `time_scale_factor`. Each span is now a word of the request text as sent, not of the normalized text, except on Mist v3 voices.

### Features

* **api:** sync public API definitions ([#22](https://github.com/rimelabs/rime-api/issues/22)) ([d0f4524](https://github.com/rimelabs/rime-api/commit/d0f4524cdb2a3c91e405c2bcc3cf0da742fa746e))
* **api:** sync public API definitions ([#28](https://github.com/rimelabs/rime-api/issues/28)) ([3a239da](https://github.com/rimelabs/rime-api/commit/3a239da19bdb8d4d3b844c68b1e7c345a19076af))

## [0.5.0](https://github.com/rimelabs/rime-api/compare/v0.4.1...v0.5.0) (2026-11-02)


### Features

* ship Python and Node.js gRPC clients ([#25](https://github.com/rimelabs/rime-api/issues/25)) ([a7a5d61](https://github.com/rimelabs/rime-api/commit/a7a5d612f6f3bbdaf2bdf0df25e439c4fb772866))

## [0.4.1](https://github.com/rimelabs/rime-api/compare/v0.4.0...v0.4.1) (2026-11-02)


### Bug Fixes

* publish complete schema sync commits ([#23](https://github.com/rimelabs/rime-api/issues/23)) ([30c317c](https://github.com/rimelabs/rime-api/commit/30c317cc2bfc7942ed57b40b4bec8e64201e8c75))

## [0.4.0](https://github.com/rimelabs/rime-api/compare/v0.3.0...v0.4.0) (2026-10-10)


### Features

* add Rust API crate and release support ([#18](https://github.com/rimelabs/rime-api/issues/18)) ([1159d94](https://github.com/rimelabs/rime-api/commit/1159d945273c1c796e883e9bac502c58c0293dd2))


### Bug Fixes

* use available Rust crate name and repair release PR push ([#20](https://github.com/rimelabs/rime-api/issues/20)) ([21138ae](https://github.com/rimelabs/rime-api/commit/21138aef58dc922dfcbcc57158999389439bbc5d))

## [0.3.0](https://github.com/rimelabs/rime-api/compare/v0.2.0...v0.3.0) (2026-10-08)


### Features

* **api:** sync public API definitions ([#14](https://github.com/rimelabs/rime-api/issues/14)) ([2afa4db](https://github.com/rimelabs/rime-api/commit/2afa4db2419302fac3396cd101ba92e7adefa522))
* **go:** publish generated protocol module with API releases ([#16](https://github.com/rimelabs/rime-api/issues/16)) ([9275e41](https://github.com/rimelabs/rime-api/commit/9275e41bc26eae8a3cef092e706acdfde2ea1502))

## [0.2.0](https://github.com/rimelabs/rime-api/compare/v0.1.0...v0.2.0) (2026-09-30)


### Features

* **api:** add STT schemas to public packages ([#12](https://github.com/rimelabs/rime-api/issues/12)) ([ac3dea5](https://github.com/rimelabs/rime-api/commit/ac3dea5644d5b14c6ceefc9bb2d4b6fa2fd26c5f))


### Bug Fixes

* **release:** handle delayed registry and draft availability ([74c0782](https://github.com/rimelabs/rime-api/commit/74c078241cd6f153d4dd8abdc3d6af88ec9b386b))

## [0.1.0](https://github.com/rimelabs/rime-api/compare/v0.0.2...v0.1.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* **api:** Remove Arcana parameters and move streamed audio into a payload oneof.

### Features

* **api:** sync public API definitions ([ec70127](https://github.com/rimelabs/rime-api/commit/ec7012725f99685859e9b22eefc8b133e6f29ec1))


### Bug Fixes

* **build:** support authoritative API schema sync ([#8](https://github.com/rimelabs/rime-api/issues/8)) ([5b593e0](https://github.com/rimelabs/rime-api/commit/5b593e04877de0f0ca7e350f88f75b4923e59bdd))

## [0.0.2](https://github.com/rimelabs/rime-api/compare/v0.0.1...v0.0.2) (2026-09-28)


### Bug Fixes

* **deps:** support protobuf 5.29.6 ([e86f0fb](https://github.com/rimelabs/rime-api/commit/e86f0fbb66d53fb15cc1511fb594688205aef80a))

## 0.0.1

- Initial Python and JavaScript packages for the public Rime API definitions.
