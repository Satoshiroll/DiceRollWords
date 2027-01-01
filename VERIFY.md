# Verifying Downloads

This page explains how to confirm that `DiceRollWords.ods` is authentic and unmodified.

## Signing Key

- Signer: Mike Miller <mykey@mikemiller.live>
- Full fingerprint (40 characters): `F7882221CEBBABD8CE89F7B50BB7E1F4D295A147`
- Public key: `publickey.asc` in this repository

If available, compare the fingerprint above with other, out of band locations, where I have published it.

## Steps

1. Download `DiceRollWords.ods`, `SHA256SUMS` and `SHA256SUMS.asc` from the latest Release.
2. Import the public key:
   `gpg --import publickey.asc`
3. Confirm the imported fingerprint matches the one above:
   `gpg --fingerprint F7882221CEBBABD8CE89F7B50BB7E1F4D295A147`
4. Verify the signature:
   `gpg --verify SHA256SUMS.asc SHA256SUMS`
   The output must say "Good signature".
5. Check the file hash (PowerShell):
   `Get-FileHash DiceRollWords.ods -Algorithm SHA256`
   The result must match the line for your file in `SHA256SUMS`.

If any step fails, do not use the file.
