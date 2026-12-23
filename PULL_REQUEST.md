Title: `docs: clarify CSP nonce setup for server-side rendering`

---

## PR Checklist

Please check if your PR fulfills the following requirements:

- [x] The commit message follows our guidelines: https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
- [ ] Tests for the changes have been added (for bug fixes / features)
- [x] Docs have been added / updated (for bug fixes / features)

## PR Type

What kind of change does this PR introduce?

- [ ] Bugfix
- [ ] Feature
- [ ] Code style update (formatting, local variables)
- [ ] Refactoring (no functional changes, no api changes)
- [ ] Build related changes
- [ ] CI related changes
- [x] Documentation content changes
- [ ] angular.dev application / infrastructure changes
- [ ] Other... Please describe:

## What is the current behavior?

The security guide lists `ngCspNonce` and `CSP_NONCE` as two ways to set the nonce, without saying that the token is not
enough with server-side rendering. Scripts added by the Angular CLI at build time, such as `ng-event-dispatch-contract`,
get no nonce from the token and are blocked by a strict `script-src` policy.

Issue Number: #66540

## What is the new behavior?

A short note recommends `ngCspNonce` for server-side rendering, explains why the token is not enough, and describes
replacing a placeholder with a unique nonce on each response.

## Does this PR introduce a breaking change?

- [ ] Yes
- [x] No

## Other information

Fixes #66540. This follows the direction given in #72362 and #59886.

Checked with a new SSR application (Angular 22.3.4, `RenderMode.Server`) in Firefox under a strict CSP: providing only
`CSP_NONCE` produced two inline script violations, including `ng-event-dispatch-contract`. Using an `ngCspNonce`
placeholder replaced on each response produced none.

The `adev` documentation build has not been run locally.
