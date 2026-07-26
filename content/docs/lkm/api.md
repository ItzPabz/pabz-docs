---
title: API reference
weight: 2
---

# API reference

Base URL is wherever you host it. Admin endpoints require
`Authorization: Bearer <LKM_ADMIN_TOKEN>`.

## GET /

Service name, status, and the endpoint list. Useful as a liveness check.

```json
{ "service": "lkm", "status": "ok", "endpoints": ["GET  /pubkey", "..."] }
```

## POST /keys (admin)

```json
{ "product": "myapp", "customer": "someone@example.com", "days": 365, "seats": 2 }
```

`days: 0` issues a perpetual key. `seats` defaults to 1.

```json
{ "id": "4f3a...", "exp": 1790000000, "seats": 2, "key": "PABZ-..." }
```

## GET /keys (admin)

Every key with its seat usage and revocation status.

## POST /keys/{id}/revoke (admin)

Marks the key revoked. Offline verification still passes -- revocation is only visible to callers
that check in, so keep your check-in interval sensible.

## POST /activate

```json
{ "key": "PABZ-...", "machine_id": "a-stable-random-id" }
```

Registers a device. Re-activating a known `machine_id` succeeds without using another seat.

Errors: `malformed` (400), `bad_signature`, `expired`, `revoked`, `seat_limit_reached` (403).

## GET /verify?key=...

```json
{ "valid": true, "seats_used": 1, "payload": { "id": "...", "product": "...", "exp": 0, "seats": 2 } }
```

Invalid keys return `{ "valid": false, "reason": "expired" }`.

## GET /pubkey

```json
{ "alg": "ed25519", "public_key": "base64url-32-bytes" }
```

Fetch once, hardcode it in your app. Do not fetch it at runtime -- an attacker who can swap the
public key can mint their own licenses.
