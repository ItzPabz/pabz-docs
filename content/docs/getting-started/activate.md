---
title: Activating your license
weight: 1
---

# Activating your license

Your license key looks like this:

```
PABZ-eyJpZCI6IjRmM2E...LnNpZ25hdHVyZQ
```

It is long because it carries a cryptographic signature. Copy and paste it -- do not retype it, and
do not add line breaks.

## Steps

1. Open the product and find **Settings -> License**.
2. Paste the whole key, including the `PABZ-` prefix.
3. Click **Activate**.

That is it. The product checks in once to register this device, then works offline.

## What "seats" means

Each license allows a fixed number of devices. Activating on a device that is already registered
does not use another seat, so reinstalling or upgrading your OS is free.

If you are out of seats, you will see `seat_limit_reached`. Contact support to release a seat or
add more.

## If activation fails

| Message              | What it means                                                        |
|----------------------|----------------------------------------------------------------------|
| `malformed`          | The key was truncated or has stray characters. Re-copy the whole key. |
| `bad_signature`      | The key was altered. Use the original key exactly as you received it. |
| `expired`            | The license period ended. Renew to get a new key.                     |
| `revoked`            | The key was cancelled. Contact support.                               |
| `seat_limit_reached` | All device slots are in use. See above.                              |

## Moving to a new computer

Activate on the new machine. If that reports `seat_limit_reached`, contact support with your key
and the old machine will be released.

## Privacy

Activation sends your license key and a device identifier. No personal files, no browsing data,
nothing else. The device identifier is a random value generated on first run.
