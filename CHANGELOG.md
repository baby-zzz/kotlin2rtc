# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [0.2.1] - 2026-12-08

### Fixed
- POM description of every published module (Maven Central refused 0.2.0 without it)

## [0.2.0] - 2026-12-08

### Changed
- Maven Central as app.babyzzz.kotlin2rtc, released by Baby Zzz's Jenkins (breaking)

## [0.1.1] - 2026-10-28

### Fixed
- core: echo the Digest algorithm only when the camera named it (Tapo refuses an unasked algorithm=MD5)

## [0.1.0] - 2026-10-28

### Added
- core: LAN HTTP transport, HTTP Digest, SOAP XML, local network rules, RTSP URLs, logger and clock
- codec: G.711, G.726, AAC RTP framing, L16, RTP/RTCP and the backchannel encoder
- onvif: WS-Discovery, ONVIF client, PTZ session, speaker level and camera probe
- rtsp: ONVIF Profile T audio backchannel client and audio pump
- cli: command line sample with discover, probe and talk
