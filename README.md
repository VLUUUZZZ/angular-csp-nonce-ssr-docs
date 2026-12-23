# Angular CSP nonce with SSR: documentation proposal

A small documentation change for [`angular/angular`](https://github.com/angular/angular). It adds a note to the
[security guide](https://angular.dev/best-practices/security#content-security-policy) explaining that applications using
server-side rendering should set the CSP nonce with the `ngCspNonce` attribute, not with the `CSP_NONCE` token alone.

Status: submitted as [angular/angular#72671](https://github.com/angular/angular/pull/72671), awaiting review. Tracks [angular/angular#66540](https://github.com/angular/angular/issues/66540).

## Contents

| File | Purpose |
| --- | --- |
| [`PROPOSAL.md`](PROPOSAL.md) | Background, test results and remaining steps |
| [`PULL_REQUEST.md`](PULL_REQUEST.md) | Pull request title and description, using Angular's template |
| [`angular-csp-nonce-ssr.patch`](angular-csp-nonce-ssr.patch) | The change to `adev/src/content/guide/security.md` |

## Applying the patch

From the root of an `angular/angular` checkout:

```sh
git apply --check /path/to/angular-csp-nonce-ssr.patch
git apply /path/to/angular-csp-nonce-ssr.patch
```

The patch was generated against commit `0d6f77b21b` (2026-12-23).
