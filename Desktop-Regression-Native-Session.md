# Native session acceptance

[Desktop regression overview](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression) · [Upstream evidence](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Upstream-Evidence) · [Portable isolation](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Portable-Isolation)

**What this checks.** A user opts into the full desktop through its public entry. The approved labwc compositor starts separately from the native client. The client uses the reviewed GTK 4, Cairo and gtk4-layer-shell libraries without a Python or PyGObject runtime in the session. The analysis tools remain on the tester's machine.

## Inputs

Use a minimal sanitized staged runtime or a reviewed list of compiled artifacts. Supply the public session and ordinary launch records, exact argument vectors, target architecture, build and entry IDs, expected layer and namespace, compositor and shared-library identities, and independent policy and runtime digests. Keep the portable app, tmux dashboard and test harness outside the full-session root.

Use a private, offline headless guest. An observed display-manager selection requires separate evidence. The automated route check executes the reviewed public entry command under isolated test conditions.

## Procedure and acceptance

1. Confirm the reviewed executable and dynamic loader, linked library closure and target architecture. Reject changed pins, missing libraries, direct or indirect Python requirements, PyGObject, test-host leakage and implicit autostart. A native GObject library is allowed.
2. Observe the ordinary route before and after selecting the session. Require a committed ordinary toplevel or the documented refusal with no surface. The ordinary route must never start labwc or request a desktop layer.
3. Select the full session. Confirm separate compositor and client launches, the reviewed loaded files, the agreed layer request, an initial commit, matching configuration acknowledgment and a buffer committed on that same surface. A reported launch or loaded library alone is insufficient.
4. Check the same build and entry against the independent lossless capture format. Verify display profile, monotonic observations, applied controls, frame order, PNG integrity and dimensions. For a real visual comparison, use the [paired procedure](https://github.com/tejas-adg/chops-shop/wiki/Desktop-Regression-Upstream-Evidence) with a reviewed same-launch sidecar and independently approved Cage pack.

Require exact artifact and role identities. A missing route, unsupported activation method, foreign architecture or missing presentation evidence cannot receive full credit. Visual tolerances and intentional transition changes belong to their existing feature tests. A binary observation cannot certify source language, compiler flags or unexercised behavior.

## Reproduce and review

From the independent kit root, use a fresh output directory.

```sh
python3 -B -W error -m native_session selftest --out runs/native-check
(cd runs/native-check && sha256sum --check SHA256SUMS)
```

For an approved real staging area, run the following. Omitting the pack leaves capture continuity unmeasured.

```sh
python3 -B -m native_session verify --root "$SHOP_ROOT" --policy "$SHOP_POLICY" \
  --pin "$APPROVED_POLICY_PIN" --launch --window 15 --out runs/native-routes \
  --plan "$DEVELOPMENT_PLAN" --pack "$SHOP_PACK"
```

Read `report.json` for route-specific issues and gaps. See `native_session/docs/OPERATOR.md` in the kit for the policy schema and paired workflow.

**Recorded status, 19 December 2026.** All 71 independent synthetic tests passed, including the package, launch, protocol, command-line and upstream gates. The artificial client produced a Cairo test card. No real compositor presented it. No native Shop package, real GTK/layer-shell launch, Cage parity, portable application or hardware action was measured. The cloud host denied direct Unix socket creation. A test marker established only the private directory handoff. Real evidence still requires a suitable isolated GUI host and approved inputs.

**Separate guest observation.** A staged native [Sky background](v2-Progress-Two-Skies-One-Room#what-moved-under-the-windows) subsequently presented under nested labwc and restarted without taking the application windows down. That exercise began inside an existing login. Public session selection, package isolation and login recovery still need the procedure above.
