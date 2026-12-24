# Changelog

## Unreleased

- Converted the middle head IMU (`robocap_segment{N}_imu_middle.db`) as the
  optional `/imu/dev0` instead of ignoring it. Caps without it still convert;
  validation reports whether it is present.

## 0.4.0 - 2026-09-20

- Added a macOS desktop application built from the same conversion and
  validation engine as the Windows app.
- Added a macOS DMG build with bundled FFmpeg and FFprobe.
- Added ad-hoc code-signing, bundle validation, packaged-tool smoke tests, and
  a macOS GitHub Actions build.
- Added macOS application-bundle tool discovery and Finder reveal behavior.
- Preserved single-session and bulk parent-folder conversion behavior across
  Windows and macOS.

## 0.3.1 - 2026-08-31

- Fixed the disabled Convert button during large multi-session validation.
- Queued conversion when clicked while remaining sessions are still validating.
- Removed full-table rebuilds after every validated segment to keep 30-90
  session batches responsive.
- Added a 90-session GUI regression test.

## 0.3.0 - 2026-08-24

- Added bulk conversion to the Windows app.
- Added recursive discovery from a parent folder and multiple-folder drops.
- Added session-aware progress, output rows, and aggregate completion results.
- Isolated validation and conversion failures so later sessions continue.
- Preserved per-session output folders and unique output filenames.

## 0.2.1 - 2026-08-20

- Added the EGL runtime dependency to headless GUI CI verification.

## 0.2.0 - 2026-08-20

- Initial open-source release.
- Added local, Windows, Docker, and S3 conversion interfaces.
- Added six-camera and optional wrist-camera discovery.
- Added MP4/IMU validation, timing checks, viewer-safe normalization, and MCAP QA.
- Added unique device/session/segment output filenames.
