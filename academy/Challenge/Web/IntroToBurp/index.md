After signing up we have this cookie:
.eJxdjUsOgzAMRO-SdRfEcSB01RP0CigEpyAgqfJRVVW9ew3L7jxvZjwf4ZbyFldxXx5zOe-LcDn5ocSVAhsSJwVTZwiVRg3W4ojWKfKyA1CAvTYtyt5xz9dtG4LdiWu52OSrWxnH8mTQGKWhYfm0Ob9impgdgRzdTZ58joGGUPeR0rELCnXbGXZqpvT_9vsDteI5HA.axJFVQ.txMEyJN5kBMe90hcvLqn_Be0Pec

This is a signed Python itsdangerous timestamped token, most commonly used as a Flask session cookie.

How It Is Encoded

The token uses URL-safe Base64 encoding separated by periods (.) and consists of three parts (plus a leading dot indicating that the payload was compressed):
1. Compressed Payload (.eJxdjUs...): A JSON object that has been compressed with zlib (indicated by the leading . and eJx header) and encoded using URL-safe Base64.
2. Timestamp (axJFVQ): A big-endian integer encoded in URL-safe Base64 representing the Unix timestamp when the token was generated (1796359509 → December 4, 2026, at 04:45:09 UTC).
3. Cryptographic Signature (txMEyJN5kBMe90hcvLqn_Be0Pec): An HMAC-SHA1 signature encoded in URL-safe Base64, used by the server to verify that the payload and timestamp have not been tampered with.

echo -n "eJxdjUsOgzAMRO-SdRfEcSB01RP0CigEpyAgqfJRVVW9ew3L7jxvZjwf4ZbyFldxXx5zOe-LcDn5ocSVAhsSJwVTZwiVRg3W4ojWKfKyA1CAvTYtyt5xz9dtG4LdiWu52OSrWxnH8mTQGKWhYfm0Ob9impgdgRzdTZ58joGGUPeR0rELCnXbGXZqpvT_9vsDteI5HA==" | tr '_-' '/+' | base64 -d | python3 -c "import sys, zlib; print(zlib.decompress(sys.stdin.buffer.read()).decode())"
{"city":"Nightcity","csrf_token":"14d32d78e435452aa4b4ac3ef17223249586419c","full_name":"starfuck","otp":"083520","password":"fucksoc@10","phone_number":"12345678","username":"starfuck"}
