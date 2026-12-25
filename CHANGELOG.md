# Changelog

All notable changes to Platinum Pizzaria for Android are documented here.

## [3.4.0] - 2026-12-25

### Added
- Native ROTK E-port card checkout, including card UUID and PIN entry.
- Password-recovery email requests from the sign-in screen.
- Automatic Supabase access-token refresh using rotating refresh tokens.
- Encrypted session storage backed by Android Keystore.
- Automatic rewards-balance refresh every 30 seconds while the home screen is open.
- A tappable “Keep Android Open” banner linking to keepandroidopen.org.

### Changed
- Updated menu and order pricing:
  - Personal Pizza: 5 KUDOS
  - One Man Combo: 7 KUDOS
  - Group Pizza: 10 KUDOS
  - Garlic Bread: 6 KUDOS
- E-port orders submit the order after the card charge succeeds; tax is calculated by the E-port server.
- Removed the FreeDroidWarn startup prompt and replaced it with the in-app Keep Android Open banner.
- Set Android version name to 3.4.0 and version code to 30400.
- Updated GitHub Actions to build and sign the release APK using the existing Android keystore secrets.
- Added retry handling for temporary failures while downloading the app icon during CI builds.

### Notes
- Rewards refresh is periodic polling, not a Supabase Realtime websocket subscription.
- GitHub OAuth is not included in this release.
- Password recovery depends on the rewards website URL being allowed in Supabase Auth redirect settings and supporting password-reset completion.
- GNU Taler checkout remains available separately and uses KUDOS test currency.
