# Verifying TraceGood's donation addresses

An address on a web page is only a claim. If tracegood.org were tampered with, or the
domain hijacked, the page would look exactly the same and the blockchain would not give
your money back. A QR code makes that worse, not better: nobody can read one by eye, so a
swapped code is invisible in a way a swapped address is not.

So the addresses are signed, and **the key that signs them is published here rather than on
tracegood.org**. Someone who controls the website does not control this page, which is the
entire point — if both lived on the same domain, whoever tampered with one would tamper
with the other and the signature would prove nothing.

This takes about two minutes.

## 1. Install minisign

```
brew install minisign          # macOS
sudo apt install minisign      # Debian / Ubuntu
sudo pacman -S minisign        # Arch
```

Windows binaries and other platforms: <https://jedisct1.github.io/minisign/>

## 2. Get the address file and its signature

```
curl -LO https://raw.githubusercontent.com/Tracegood/.github/main/addresses.txt
curl -LO https://raw.githubusercontent.com/Tracegood/.github/main/addresses.txt.minisig
```

## 3. Verify

```
minisign -Vm addresses.txt -P 'RWQ5NeXhuy3asJCfGJ90PSCHE//lJUFjHShf8KHL3gjxGtlX065Q1dQL'
```

That public key is also printed on **<https://github.com/Tracegood>**, which is where you
should read it from rather than trusting this file alone.

Its key ID is **B0DA2DBBE1E53539**.

A successful verification prints the **trusted comment**, which currently reads:

```
TraceGood donation addresses, signed 2026-11-29
```

That comment is covered by the signature and cannot be altered without our secret key. The
other comment line in the signature file — the one labelled `untrusted comment` — is **not**
signed and can be edited by anyone. Ignore it.

## 4. The step that actually protects you

**Compare the addresses in `addresses.txt`, character by character, against the ones shown
on [tracegood.org/transparency](https://tracegood.org/transparency).**

Do not skip this. The signature proves the file came from us. It says nothing about what
the website is currently displaying — and a tampered website is the threat this whole
exercise exists to catch. If you scan a QR code, check the address your wallet shows before
you confirm; every wallet displays the destination, and that is the only moment a swapped
code becomes visible.

Check the whole string, not the first few characters. An attacker who can generate an
address matching your first six characters can usually match the last six too.

## What this does and does not prove

**It proves** the address file was produced by whoever holds the TraceGood minisign secret
key, and has not been altered since.

**It does not prove** the money is well spent, that the organisation is registered — it is
not — or that donations are tax-deductible — they are not. It does not prove the website is
showing you the same addresses; only your own comparison does that.

## If anything does not match

**Do not send anything.** Write to **support@tracegood.org** and tell us what you saw. If
the signature fails, or the file disagrees with the website, assume the website is
compromised until we say otherwise.

Never act on an address sent to you in an email, a direct message or a comment, even one
that looks like it came from us. Type tracegood.org into your browser yourself.

## Addresses with no signature

The website marks any unsigned address in red and says plainly that you have no way to
detect a tampered page for it. That warning is accurate. Treat such an address the way you
would treat any address you found on the internet.

## When this file changes

It is re-signed whenever an address changes, and the trusted comment carries the date. An
older copy of `addresses.txt` is not wrong, but it may be out of date — always re-download
both files rather than reusing ones you saved earlier.
