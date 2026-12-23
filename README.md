# File encryption and decryption

A CLI tool for encrypting files with Fernet from the `cryptography` library: AES-128 in CBC mode with an HMAC-SHA256 tag, so the ciphertext is authenticated as well as confidential. Built to handle key material and file I/O correctly before using crypto in anything bigger.

## Run

```bash
pip install -r requirements.txt

python app.py generate-key --out secret.key
python app.py encrypt --key secret.key --in plain.txt --out encrypted.bin
python app.py decrypt --key secret.key --in encrypted.bin --out recovered.txt
```

## Sample run

```
[+] Key saved to secret.key
[+] Encrypted file written to encrypted.bin
[+] Decrypted file written to recovered.txt
```

Round trip verified: `recovered.txt` matches `plain.txt` byte for byte.

## How it works

- Key generation uses `Fernet.generate_key()`: 32 random bytes, base64-encoded.
- Encryption produces a timestamped token with an HMAC tag, so a modified byte anywhere in the ciphertext fails authentication on decrypt instead of returning garbage.
- The key file is written with owner-only permissions.

## Limitations

- The key sits next to the ciphertext in these examples. Real use needs the key in a KMS, a hardware token, or at minimum a separate machine.
- No key rotation, no password-derived keys, no integrity check on the key file itself.
- Loads the whole file into memory, so it is fine for small files only.

## Next

Add passphrase-based key derivation with scrypt or PBKDF2, streaming encryption for large files, and key rotation.
