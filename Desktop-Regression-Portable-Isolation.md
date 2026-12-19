# Portable app and dashboard isolation

[Desktop regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Native session acceptance](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Native-Session)

The portable app and tmux dashboard retain their own runtime choices. The Python-free requirement applies to the full selected session. Test that adding the session leaves ordinary launches, user choices and test profiles intact.

## Inputs and procedure

Use independent disposable profiles with fabricated labels, a reviewed portable public entry, the documented dashboard command, a private test terminal and a clean ordinary desktop. Record the initial desktop choice, launcher and synthetic witness-file hashes and the visible window roles. Never attach to an existing user compositor or tmux server.

| Scenario | Expected behavior |
| --- | --- |
| Portable alone, then alongside the session package | The same entry opens a normal window, takes focus, closes and reopens. No new compositor, desktop layer, default change or autostart. |
| Session selected with both sibling packages absent | The native session reaches its reviewed role without a portable dependency or cross-launch. |
| Return to the ordinary desktop | The original choice, portable launcher, role and synthetic witness values remain unchanged. |
| Portable within the selected session, where supported | An ordinary window uses the existing compositor. Closing it leaves the selected session responsive. |
| Remove one package at a time in separate disposable copies | The remaining entry keeps its documented behavior. A missing dependency must never silently launch another product. |
| Dashboard before and after selecting the session | The same documented command runs and exits in the private terminal. The dashboard remains independent of the desktop choice. |

Compare against a portable-only observation on the same image. Require exact public entry, role, default and witness identity. Record first interactive frame and close timing. Pin any timing tolerance independently before judging a candidate. Keep missing behavior contracts or unsupported platforms unmeasured.

## Reproduce the limited automated control

```sh
python3 -B -m unittest -v \
  native_session.tests.test_package.Launch.test_sibling_portable_python_and_profile_are_untouched
```

**Recorded status, 19 December 2026.** The synthetic sibling files stayed outside the native dependency scan and byte-identical through ordinary, selected and repeated ordinary launches. This exercised a fabricated Python/gi witness, launcher, dashboard file and profile. No real portable or tmux entry was run. The eight detailed product cases in `native_session/docs/PORTABLE.md` need separate sanitized packages and a documented user interaction contract.
