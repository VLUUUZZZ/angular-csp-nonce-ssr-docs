# Angular CSP nonce documentation proposal

## Target

`angular/angular`, file `adev/src/content/guide/security.md`, section **Content security policy**.

## Problem

The guide presents `ngCspNonce` and the `CSP_NONCE` injection token as two ways to set the nonce. It says the token cannot
be used with critical CSS inlining, but does not mention server-side rendering (SSR) or event replay.

With SSR, the token only reaches scripts that Angular creates at runtime. Scripts that the Angular CLI adds at build time,
such as `ng-event-dispatch-contract`, get no nonce and are blocked by a strict `script-src` policy.

## Maintainer position

- [#59886](https://github.com/angular/angular/issues/59886) (closed): the token is primarily for client-side rendered
  applications; SSR needs `ngCspNonce`.
- [#66540](https://github.com/angular/angular/issues/66540) (open, labelled `area: docs`): the same report again. A
  maintainer invited a documentation update.
- [#72362](https://github.com/angular/angular/pull/72362) (closed): a code fix was declined in favor of clarifying the
  security guide under #66540.
- [#66589](https://github.com/angular/angular/pull/66589) (closed as stale): an earlier documentation attempt. A reviewer
  found it too dense, so this proposal is a single note.

## Proposed change

Add one note after the existing critical CSS note. It recommends `ngCspNonce` for SSR, explains why the token is not
enough, and describes replacing a placeholder on each response.

## Test results

Tested on 2026-12-23 with Angular 22.3.4, Angular CLI 22.3.2 and Node.js 24.22.0: a new SSR application with one click
handler, `RenderMode.Server` and default hydration, loaded in Firefox. Both variants sent this header, with a fixed test nonce:

```txt
default-src 'self'; style-src 'self' 'nonce-test123'; script-src 'self' 'nonce-test123'
```

| Inline script | `CSP_NONCE` token on the server | `ngCspNonce` placeholder |
| --- | --- | --- |
| `ng-event-dispatch-contract` | No nonce | Nonce set |
| `__jsaction_bootstrap` call | Nonce set | Nonce set |
| Critical CSS loader | No nonce | Nonce set |
| **CSP violations reported by Firefox** | **2** | **0** |

## Security benefit

The note helps applications keep a strict `script-src` policy instead of adding `'unsafe-inline'`. This is a documentation
improvement, not a newly discovered vulnerability.

## Remaining steps

- Confirm that the Angular documentation build (`adev`) passes in CI. It has not been run locally.
- Get [#72671](https://github.com/angular/angular/pull/72671) reviewed and merged by the Angular maintainers.
- After merge, wait at least one month without revert before submitting to Google Patch Rewards. Google decides whether the
  patch qualifies and the reward amount; no payout is guaranteed.

## Scope and attribution

This proposal is based on public documentation and maintainer comments. It does not claim the underlying issue as a new
discovery. Testing used only a local sample application.
