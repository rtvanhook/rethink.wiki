`rethink` documents how to *write* a device ([Adding support for a new device](Adding-support-for-a-new-device)) and
how to *install* rethink ([Installing rethink-cloud](Installing-rethink‐cloud)), but not the path between them: how to
get **one new device file** running against **your own appliance** on a machine that runs the stock
`ghcr.io/anszom/rethink:dev` image — without rebuilding or publishing an image every iteration. This page is that path.
It is how the [`F3P2CYUBE__`](Appliance:F3P2CYUBE__) washer was developed, deployed and tested live, dozens of times, on a
Raspberry Pi running the stock image.

## The model

- The image is a frozen filesystem. The application is the **compiled** JavaScript under `/app/dist/`; the container runs
  `node dist/rethink-cloud.js`. Node reads those files **once, at startup**.
- Docker can place a file from the host **on top of** any path inside a container (a *bind mount*). The process sees your
  file at that path instead of the image's. The image itself is untouched.
- A new device is exactly **two** compiled files: the device itself, `dist/cloud/devices/<MODEL>.js`, and the registry
  that imports it, `dist/cloud/ha_bridge.js` — the model-id → class map lives in `ha_bridge`, and without overlaying it the
  image never learns the new model exists.

So: build the fork on your workstation, ship those two files, mount them over the image's copies read-only, recreate the
container. No image build, no registry push, and the next iteration is the same three steps.

## The invariant that makes it work

The overlaid `ha_bridge.js` imports **every** device by relative path. Two of those imports resolve to your overlay; all the
others resolve to the image's own `dist/`. That only works if **your fork's device set equals the image's device set plus
exactly the files you overlay**. Rename or add anything else under `cloud/devices/` and the container fails to import it.
Keep the fork on the same base as the image you run.

## The recipe

1. **Build** in the fork: `npm run build` (the build tsconfig excludes tests). Confirm `dist/cloud/devices/<MODEL>.js` and
   `dist/cloud/ha_bridge.js` exist.
2. **Stage** just those two files in an overlay directory and **ship** them to the host running the container
   (rsync/scp) — *before* the next step; see the second trap.
3. **Mount** them in the compose file for the `rethink` service:

   ```yaml
       volumes:
         - ./appdata/rethink:/app/data
         - ./rethink-overlay/<MODEL>.js:/app/dist/cloud/devices/<MODEL>.js:ro
         - ./rethink-overlay/ha_bridge.js:/app/dist/cloud/ha_bridge.js:ro
   ```

4. **Recreate** — not merely `up`:

   ```
   docker compose up -d --force-recreate rethink
   ```

5. **Verify**: `docker inspect rethink` lists both overlay mounts; the log shows the device decoding and publishing
   (`rethink/<deviceId>/…`) instead of `<MODEL> unknown`. The appliance reconnects on its own after the restart — allow it
   its next status frame (up to a minute in standby).

A small idempotent script that does all five is the right shape; re-run it for every iteration.

## The traps

- **`up -d` alone does nothing when only the file contents changed.** Compose recreates a container on a *configuration*
  change; new bytes inside an already-mounted file are not one, so the running Node process keeps the code it read at
  startup. `--force-recreate` is required every time.
- **The host files must exist before `up`.** If a bind-mount source is missing, Docker silently creates an empty
  **directory** at that path — the mount "succeeds" and the app breaks obscurely. Ship first, then recreate.
- **Never recreate while the appliance is running a cycle.** Recreating drops the appliance's MQTT session. The module
  reconnects, but you lose frames — and on a washer you are restarting the control path under a live load. Gate the deploy
  on the appliance being idle.
- **Verification needs a frame.** Right after a recreate the log is empty until the appliance emits its next status frame;
  "no publish yet" is not "broken".

## Bridge mode and the container's own DNS

Bridge mode requires the rethink instance to reach LG's **real** cloud, while your appliances must be redirected
(DNS-spoofed) to rethink. If the container resolves names through the same resolver that spoofs `*.lgthinq.com` for the
appliances, rethink resolves LG's cloud to **itself**, and bridge mode loops. The installation guide warns of this in one
sentence; the concrete fix in compose is to pin the container's resolver to your real upstream resolver (typically the
gateway), not the spoofing one:

```yaml
    dns:
      - <your real upstream resolver>   # NOT the resolver that spoofs LG's names for the appliances
```

The appliances keep resolving through the spoofing resolver and are still redirected to rethink; only rethink's own
outbound lookups bypass it. Once bridge mode is switched off for good the pin is harmless and can stay.
