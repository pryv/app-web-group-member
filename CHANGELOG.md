# Changelog

## 0.1.4 - 2026-12-16

### Security

- `react-router` 7.18.8 (GHSA-2rq8-3rm6-2w8f and GHSA-qhgm-jj2j-75wj, high, runtime).
- Build tool `vite` raised to 8.4.4 (GHSA-p4f5-76q4-ffq7, critical: a network-exposed development server allowed
  remote code execution; development server only).

## 0.1.3 - 2026-10-23

### Changed

- An invite or membership link is shown, copied or turned into a QR code only when it is an http(s) URL (as in app-web-user-account); a newly created invite whose link is not one is reported as an error.

## 0.1.2 - 2026-10-20

### Added

- `allowedServiceInfoUrls` in `settings.json` (as in app-web-user-account): when set, the page address's `pryvServiceInfoUrl` may name only those platforms and `serviceInfoUrl` (always allowed); a link naming another platform is refused before any request is sent to it, and the sign-in page says the page does not serve the platform named in the link. `[]` (or a list with no valid entry) means `serviceInfoUrl` only; the key absent means any platform, as before. URLs are compared once normalised, never by prefix. Recommended for every single-platform deployment. The GitHub Pages copy keeps `{}` and serves any platform.

## 0.1.1 - 2026-10-20

### Added

- `pryvServiceInfoUrl` query parameter (as in app-web-user-account): the page address can name the members' platform, for example `?pryvServiceInfoUrl=https%3A%2F%2Fsandbox.pryv.me%2Freg%2Fservice%2Finfo`. An absolute http(s) URL wins over `serviceInfoUrl` from `settings.json` (and its build-time fallback); any other value is ignored. It is used only to fetch the platform's service info. The GitHub Pages copy, which ships an empty `settings.json`, can now be opened against a platform.

## 0.1.0 - 2026-10-20

### Added

- First version of the reference member app for Pryv group accounts, a static web app with no backend (React, Vite, TypeScript, Tailwind):
  - sign-in to the member's own account with a standard Pryv auth request (`read` on `:_cmc:inbox`, `contribute` on `:_cmc:apps:<appCode>`), kept in `sessionStorage` for the tab;
  - join a group: membership request (`requestMembership`), hand-off by QR code to the group platform's account app (`account/memberships?capabilityUrl=...`), the same link as text and the bare request link for pasting; an account app that is not configured is derived from the sign-in page only for a group on the member's platform; waiting for the approval (`waitForMembership`), going on after a transient error;
  - the member's groups and, per team, the patients and waiting invites (`listInvites` through the membership);
  - patient invites as delegable grants (`createInvite` with `accessType: 'app'` on the team stream), with the patient's link, the bare link and a QR code;
  - opening a patient: member access from the group's core (`requestMemberAccess`), kept in memory only, then a read-only timeline from the patient's core; short retries on "in flight" and "patient core unreachable";
  - leaving a group (`leaveMembership`) after an in-app confirmation;
  - readable messages for the client API's error ids; tokens masked in any displayed content and never logged;
  - configuration through `settings.json` with build-time fallbacks; English catalog; themeable colour tokens;
  - unit and page tests (Vitest) and hermetic end-to-end tests (Playwright).
- Requires `@pryv/cmc` 3.21.0 or later (from npm, locked in `package-lock.json`) and open-pryv.io 2.0.0-rc.53 or later.
