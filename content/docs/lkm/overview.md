---
title: Overview
weight: 1
---

# License Key Manager

The service that issues and validates license keys.

A key is a signed statement -- product, customer, expiry, seat count -- that anyone can verify but
only the issuer can produce. Because the signature travels inside the key, your application checks
it offline with a public key and never has to call home.

```
PABZ-<base64url(payload)>.<base64url(signature)>
```

The payload is readable by anyone holding the key. It is tamper-proof, not secret.

## What the server is still needed for

- Issuing keys.
- Counting activated devices against the seat limit.
- Revoking a key that was refunded or leaked.

## Pages

- [API reference]({{< relref "api" >}})
- [Verifying a key in your app]({{< relref "verify" >}})
