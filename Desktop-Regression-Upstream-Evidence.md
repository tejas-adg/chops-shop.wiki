# Upstream test evidence and paired launches

[Desktop regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Native session acceptance](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Native-Session)

Use upstream outcomes to narrow down failures. A passing upstream run establishes only its named checks on the identified stack. The Shop verdict requires independent Shop evidence.

## Evidence groups

| Reviewed upstream source | Observations to keep separate |
| --- | --- |
| [Wayland tests](https://github.com/wayland-mirror/wayland/blob/main/tests/meson.build) | Client, connection, display, socket, queue and event-loop outcomes. |
| [labwc 0.9.3 smoke test](https://github.com/labwc/labwc/blob/0.9.3/scripts/ci/smoke-test.sh) | The matching release's headless smoke outcome and termination status. |
| GTK [testsuite](https://github.com/GNOME/gtk/blob/main/testsuite/meson.build) and [reftests](https://github.com/GNOME/gtk/blob/main/testsuite/reftests/README) | Wayland backend tests and GTK's own reference-image comparisons. Keep their references outside Shop visual tests. |
| [GTK4 Layer Shell integration notes](https://github.com/wmww/gtk4-layer-shell/blob/main/test/README.md) | Public protocol observations in the upstream isolated mock compositor. No session-lock test is accepted. |

For each attempted group, record the reviewed test-definition blob, source revision, release, package patches, actual linked versions and binary digests, runner, backend and separate sanitized log digest. Check each identity against the independently pinned target. A file name or moving branch does not establish a linked version. Keep **passed**, **failed**, **skipped** and **not run** distinct. Preserve the reported outcome of a mismatched run as **unscored**. Missing evidence cannot become a pass.

## Reproduce the receipt check

The fast test uses synthetic inputs. The import command consumes independently supplied evidence and runs no upstream suites.

```sh
python3 -B -m unittest -q native_session.tests.test_gate.UpstreamReceipts
python3 -B -m native_session upstream --target "$TARGET" --target-pin "$APPROVED_TARGET_PIN" \
  --receipts "$REVIEWED_RECEIPTS" --out runs/upstream-results.json
```

See `native_session/docs/upstream-sources.json` for the reviewed definitions and `native_session/docs/CAPTURE-AND-RESULTS.md` for the receipt fields and expected backends.

## First real paired run

Use an independently built vanilla layer-shell client and native Shop in separate disposable roots. Require different client builds and an identical reviewed labwc executable, configuration, linked stack, headless output and renderer. Exercise each through its selected public entry.

```sh
python3 -B -m native_session pair --target "$TARGET" --target-pin "$APPROVED_TARGET_PIN" \
  --vanilla-root "$VANILLA_ROOT" --vanilla-policy "$VANILLA_POLICY" \
  --shop-root "$SHOP_ROOT" --shop-policy "$SHOP_POLICY" \
  --window 60 --observer-runtime --out runs/paired
```

1. Run vanilla first. A failed control blocks Shop attribution. Record its own `vanilla/report.json`.
2. Run Shop under the same isolated configuration and record `shop/report.json`. During this launch observe only the new Shop display in the private runtime folder. Never use a control frame for Shop.
3. Verify both logs, the Shop entry and root, run ID, lossless capture and same-launch timestamps. Use `compare-shop` with an independently reviewed sidecar, pair pin and approved Cage manifest. A pair launch alone establishes no visual verdict.
4. Report intentional v2 behavior, external correctness and physical Pi boot or shutdown separately.

**Recorded status, 19 December 2026.** All 11 synthetic receipt tests and eight paired-launch controls passed. A planted patch mismatch was unscored. A failing vanilla route prevented the second launch. In that synthetic exercise the ten actual upstream evidence groups were **not run**. No genuine vanilla GUI, native Shop or Cage output was available. The cloud host lacked the required GUI stack and denied direct Unix socket creation. A real pair requires an isolated host with working local Wayland sockets.

**Separate visible control.** The [Sky workshop](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows) later ran a stock GTK4 Layer Shell demo followed by the installed Sky client on matched nested labwc outputs. This checks the guest display path. The developer also ran the labwc 0.9.3 headless smoke script separately. Neither observation qualifies the full set of upstream suites or the paired runner above.
