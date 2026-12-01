# PR review: Chat composer destination lock and spoken-language support

Item: 2026-11-29_chat-composer-lock-and-language · Base: d332842 (mobile, the item's start; its PR base is `release/develop`) · Reviewed: 2026-11-30 @ 1e8aff2 plus the text fixes of findings 1 and 3, committed as 2bbc851 (mobile `feature/responsive-channel-chat`) · Verdict: READY

Second review. The first (READY @ 7bb31da, in the git history of this file) came before the code review, F18 and F19. Checks were run again on everything;
the source diff 7bb31da..1e8aff2 was read in full, the older part was not re-read. The code is in ShatteredArchive-Mobile-Apps.

## Check results

| Check | Command | Result |
|---|---|---|
| Lint | eslint on the 52 changed `.ts`/`.tsx` files | 0 errors, 127 warnings (120 in the first review; old and new lines not separated) |
| Format | the package has no `format` script | not run: none |
| Type-check | `tsc --noEmit` | clean |
| Build | release APK of the local edition, built 2026-11-30 17:20, after the last source edit (17:10); its bundle holds the F19 text | BUILD SUCCESSFUL then (not the store build); not rebuilt for this review. No Kotlin change since 8ad1278 |
| Tests | full jest suite, `--runInBand` | 198/198 suites, 3418 passed, 3 skipped (the working tree also holds local files that are not in the branch, with tests of their own) |
| Coverage of added lines | jest coverage against `git diff -U0 d332842..HEAD` | all added code covered, 27 of 27 changed source files. `app/(tabs)/` needs a glob without parentheses (`app/*tabs*/`), or jest leaves it out of the report unnoticed |
| Branch | against the remote | 0 behind `release/develop` and `main`; pushed, with the text fixes (2bbc851) |
| Doc impact | `check-doc-impact.mjs` | 0 unresolved |

## Findings

Blocking (both fixed on 2026-11-30; type-check, lint of the file, full suite and doc impact re-run: same results)
1. FIXED. `app/(tabs)/explore.tsx:64` · end-user documentation must match the behaviour · Help says "If Send is greyed out, the line under the box says why." Since F12 the reason is in the empty box, or on the strip above it once there is text. Fix: say that.
2. FIXED. `test-results.md` · work-item completeness · the code-review block says "Not committed" and 3408 tests, there is no block for F18 and F19, and Final state describes 7bb31da. Fix: add the block and bring Final state to 1e8aff2.

Non-blocking
3. FIXED. `components/chat/.annotated:10` says "a hint under the field says why Send is disabled"; same cause as 1.
4. `summary.md` and `PR_BODY.md` describe the state before the code review (F1-F17, 3386 tests, two files not committed). `/pr-package` refreshes them.
5. The plan has no amendment for the code-review fixes, F18 and F19, nor `pointer-interaction.md` / `unread-indicators.md` among its edge-case files. `signoff-findings.md` and this review hold the record.
6. `features/chat/speak-command.ts:26` is over 160 characters. No standard sets a limit and lint passes.
7. Not verified on a device: Conclave (no member), languages after a login with GMCP off (tests only), iOS.
8. The web copies of `chat-classifier.ts` and `chat-display-text.ts` are behind (owner decision A13, proposal `2026-11-30_web-session-gate-quit-to-menu`).

No Personal or Restricted values found in the mobile diff or in this folder's documents (search for addresses, device ids, user paths, keys, local-edition names). The screenshots were not looked at again; they are unchanged since the first review.

## Standards coverage

TypeScript/TSX: `docs/standards/typescript.md` (mobile section): no `any` added outside tests, no network call, no new dependency, the two added `console.warn` calls have fixed messages. Kotlin: MISSING (one native file, unchanged since the first review); the owner's to define.

## Edge-case coverage

Triggered by 7bb31da..1e8aff2; the first review's rows stand for the rest.

| Catalog file | Triggered | Proof |
|---|---|---|
| message-composers | COMPOSE-01, 06 (F19: pick over a channel word) | `ChatComposer-test.tsx`, `chat-view-store-test.ts`; owner's device check |
| message-composers | COMPOSE-03 (stale reasons, language sheet reason) | `ChatComposer-test.tsx`, `ChatComposer-language-test.tsx` |
| connection-lifecycle | CONNLIFE-02, 04 (`speak` at the menu, waits and refusal dropped) | `speak-command-test.ts`, `session-gate-test.ts`, `ChatComposer-language-test.tsx` |
| command-templates | CMDTPL-03 (list and change waits apart) | `speak-command-test.ts`, `script-engine-session-events-test.ts` |
| web-to-app-port | PORT-02 (two settings saves), PORT-03 (recipient, languages on the quit line) | `chat-settings-storage-test.ts`, `chat-view-store-test.ts`, `speaking-language-store-test.ts` |
| pointer-interaction | POINTER-04 (interrupted swipe) | `useChannelSwipe-test.ts`; owner's device check |
| pointer-interaction | POINTER-05 (F18: rows stay, list placed once per opening) | `ChatComposer-language-test.tsx`; owner's device check |

Classifiers added by the work: CONNLIFE-04, COMPOSE-06, CMDTPL-03, INSET-03 (owner-approved). Proposed by this review: none.

## PR template readiness (`.github/PULL_REQUEST_TEMPLATE.md`; the mobile repository has no template)

| Section | State |
|---|---|
| Summary, Type of Change, Motivation and Context, Additional Notes | Answerable (item.md, tech-plan.md, signoff-findings.md) |
| How Has This Been Tested | Unit: Answerable. Manual: Answerable, F1-F19 confirmed by the owner on an Android phone. Integration: none |
| Follows the coding standards | Answerable (TypeScript); Kotlin has no standard |
| I ran `pnpm lint` | Answerable: changed files linted directly, 0 errors (`expo lint` re-run when packaging: 0 errors; over the whole branch one error, `chat-store.ts:66`, also on `main`) |
| I ran `pnpm test` (including coverage) | Answerable |
| I ran `pnpm build` | Gap this review does not close: only the local edition was built |
| I ran `pnpm typecheck` | Answerable: `tsc --noEmit`; the package has no such script |
| Tests added | Answerable |
| Documentation updated | Answerable (findings 1 and 3 fixed) |
| Targets `release/dev` | Not for the mobile code (`release/develop`) |
| Breaking Changes | Answerable: none; storage keys are additive, no route or dependency change |

## Not run

Format (no script); integration tests (none); a new build; iOS; a store build; the pull request's own CI and reviews (no GitHub CLI or connector here).
