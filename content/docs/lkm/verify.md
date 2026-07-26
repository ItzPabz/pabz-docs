---
title: Verifying a key in your app
weight: 3
---

# Verifying a key in your app

Verification is offline. Split the key, check the signature against your hardcoded public key,
then check the expiry.

> [!WARNING]
> **Hardcode the public key.** Fetching it at runtime means anyone who can intercept that request
> can hand your app their own public key and mint unlimited licenses.

## Python

```python
import base64, json, time
from nacl.signing import VerifyKey   # pip install pynacl

PUBLIC_KEY = "paste-the-base64url-from-/pubkey"

def _b64(s: str) -> bytes:
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def verify(key: str) -> dict:
    body_b64, sig_b64 = key.removeprefix("PABZ-").split(".")
    body = _b64(body_b64)
    VerifyKey(_b64(PUBLIC_KEY)).verify(body, _b64(sig_b64))   # raises if forged
    payload = json.loads(body)
    if payload["exp"] and payload["exp"] < time.time():
        raise ValueError("expired")
    return payload
```

## JavaScript

```js
const PUBLIC_KEY = "paste-the-base64url-from-/pubkey";

const b64 = (s) =>
  Uint8Array.from(atob(s.replace(/-/g, "+").replace(/_/g, "/")), (c) => c.charCodeAt(0));

export async function verify(key) {
  const [bodyB64, sigB64] = key.replace(/^PABZ-/, "").split(".");
  const body = b64(bodyB64);
  const pub = await crypto.subtle.importKey("raw", b64(PUBLIC_KEY), "Ed25519", false, ["verify"]);
  if (!(await crypto.subtle.verify("Ed25519", pub, b64(sigB64), body))) throw new Error("bad_signature");

  const payload = JSON.parse(new TextDecoder().decode(body));
  if (payload.exp && payload.exp < Date.now() / 1000) throw new Error("expired");
  return payload;
}
```

## Revocation

Offline verification cannot see revocations -- that is the tradeoff for working without a network.
If you need it, call `GET /verify` on a schedule (weekly is usually plenty) and cache the result.
Treat a failed check-in as valid, not invalid, or every customer breaks when your server does.

## Choosing a machine_id

Generate a random value on first run and store it. Do not use a MAC address or hardware serial:
they change, they are shared inside VMs, and they are personal data you do not need.
