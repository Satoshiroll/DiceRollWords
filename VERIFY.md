# Verifying Downloads

This page explains how to confirm that `DiceRollWords.ods` is authentic and unmodified.

## Prerequisites

You need GnuPG (`gpg`) to check the signature:

- Windows: install [Gpg4win](https://www.gpg4win.org/)
- macOS: install [GPG Suite](https://gpgtools.org/) or run `brew install gnupg`
- Linux: install `gnupg` with your package manager (for example `sudo apt install gnupg`)

To confirm it is installed, run `gpg --version`.

## Signing Key

- Signer: Mike Miller <mykey@mikemiller.live>
- Full fingerprint (40 characters): `F7882221CEBBABD8CE89F7B50BB7E1F4D295A147`
- Public key: `publickey.asc` in this repository

If available, compare the fingerprint above with other, out of band locations, where I have published it.

## Steps

1. Download `DiceRollWords.ods`, `SHA256SUMS`, `SHA256SUMS.asc`, and publickey.asc from the latest Release into one folder, and open a terminal in that folder (PowerShell on Windows, Terminal on macOS or Linux).
2. Import the public key:

       gpg --import publickey.asc

3. Confirm the imported fingerprint matches the one above:

       gpg --fingerprint F7882221CEBBABD8CE89F7B50BB7E1F4D295A147`

4. Verify the signature. The output must say "Good signature":

       gpg --verify SHA256SUMS.asc SHA256SUMS

5. Compute the file's SHA-256 hash using the command for your system:

   - Windows (PowerShell): `Get-FileHash DiceRollWords.ods -Algorithm SHA256`
   - macOS: `shasum -a 256 DiceRollWords.ods`
   - Linux: `sha256sum DiceRollWords.ods`

6. Open `SHA256SUMS` in any text editor. Find the line for `DiceRollWords.ods` and compare its 64-character hash with the one from step 5. Case does not matter. They must be identical, character for character.

If any step fails, do not open the file.

