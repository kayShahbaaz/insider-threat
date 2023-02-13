# Writeup 05 — Password Hash Extraction & Cracking
**Project: The Insider Threat**

---

## Objective

The SQL Injection phase extracted five MD5 password hashes from the users table. This phase covers cracking those hashes offline using John the Ripper and Hashcat — and understanding why the choice of hashing algorithm is what made this trivially fast.

---

## The Hashes

After the SQLMap dump, the extracted hashes were saved in username:hash format:

```
admin:5f4dcc3b5aa765d61d8327deb882cf99
gordonb:e99a18c428cb38d5f260853678922e03
1337:8d3533d75ae2c3966d7e0d4fcc69216b
pablo:0d107d09f5bbe40cade3de5c71e9e9b7
smithy:5f4dcc3b5aa765d61d8327deb882cf99
```

Before running any tool, one observation stood out immediately: `admin` and `smithy` have the **identical hash** — `5f4dcc3b5aa765d61d8327deb882cf99`. This tells us they use the same password without cracking a single hash. This is only possible because the hashes are unsalted — with per-user salts, identical passwords produce completely different hash values.

---

## Identifying the Hash Type

MD5 produces 32 hexadecimal characters. That's the format here. Confirmed with hash-identifier:

```bash
hash-identifier
# paste: 5f4dcc3b5aa765d61d8327deb882cf99
# Output: MD5
```

MD5 — designed in 1992 for data integrity verification, not password storage. It was built to be fast. That speed is what makes it dangerous here.

---

## John the Ripper — Dictionary Attack

```bash
john --format=raw-md5 \
 --wordlist=/usr/share/wordlists/rockyou.txt \
 hashes.txt
```

Output:

```
Loaded 5 password hashes with no different salts (Raw-MD5)
password (admin)
abc123 (gordonb)
charley (1337)
letmein (pablo)
password (smithy)

5g 0: DONE
5 password hashes cracked, 0 left
```

**2 seconds. 100% cracked.**

All five passwords are in the first few thousand entries of rockyou.txt. The cracking was so fast the tool barely had time to display progress before finishing.

---

## Hashcat — GPU Verification

To verify and demonstrate GPU-accelerated cracking speed:

```bash
# Extract just hash values for Hashcat
cut -d: -f2 hashes.txt > hashes_only.txt

hashcat -m 0 -a 0 \
 hashes_only.txt \
 /usr/share/wordlists/rockyou.txt \
 -r /usr/share/hashcat/rules/best64.rule \
 -o cracked.txt --show
```

Result: all five hashes cracked in under 3 seconds, confirmed.

The `-m 0` flag specifies MD5. The `best64.rule` file applies 64 common password transformations to each wordlist entry — capitalisation, appended numbers, l33tspeak substitutions — exponentially expanding coverage while remaining far faster than pure brute force.

---

## Why MD5 Is Catastrophically Wrong for Passwords

The core issue is speed. MD5 was designed to be fast — that is the opposite of what you want for password storage.

| Algorithm | Hashes/sec (GPU) | Time for rockyou.txt |
|-----------|-----------------|----------------------|
| MD5 | 800,000,000+ | < 20 milliseconds |
| SHA1 | 400,000,000+ | < 35 milliseconds |
| bcrypt (cost 12) | ~1,200 | ~3 hours |
| Argon2id | ~500 | ~8 hours |

bcrypt and Argon2id are **intentionally slow**. That computational cost is the entire security mechanism — it makes offline cracking infeasible at scale even after a hash database is stolen.

---

## The Salting Problem

These hashes are unsalted — every user's password is hashed directly with no unique per-user value mixed in. Consequences:

- Identical passwords produce identical hashes (admin = smithy, visible before cracking)
- Precomputed rainbow tables work directly against the database
- Cracking one instance of a common password cracks all users who share it

With bcrypt, every hash includes a randomly generated salt baked into the output. The same password hashed twice produces two completely different strings. Rainbow tables become useless.

---

## Cracked Credentials

| Username | Password |
|----------|---------|
| admin | password |
| gordonb | abc123 |
 | charley |
| pablo | letmein |
| smithy | password |

All five accounts fully compromised. These passwords can now be used for credential stuffing against any other service these users have accounts with — email, banking, corporate VPN — wherever they reused the same password.

---

## Fix

One function call in PHP eliminates this entire class of vulnerability:

```php
// At registration — hash and store
$hash = password_hash($password, PASSWORD_BCRYPT, ['cost' => 12]);
// Store $hash in database

// At login — verify
if (password_verify($submitted_password, $stored_hash)) {
 // Authenticated
}
```

`password_hash()` automatically generates a unique random salt per user, uses bcrypt with configurable cost, and produces a self-contained hash string that includes the algorithm, cost, and salt — no separate management required.

For new applications, `PASSWORD_ARGON2ID` is the current recommended choice. For existing MD5 databases: on next login, verify with old MD5 method, immediately re-hash with bcrypt, update the stored value. Force password resets for all users.

---

_@kayShahbaaz (kayn0x)_