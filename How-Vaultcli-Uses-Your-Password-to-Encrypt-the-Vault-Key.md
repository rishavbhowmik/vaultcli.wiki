**Vaultcli** never encrypts your secrets directly with your password. Instead, it uses your password to *protect* a randomly generated vault key — **key wrapping**. It allows password changes or key rotation without re-encrypting all your data.

### **How it works (with OpenSSL)**

1. **Generate Vault Key**

   A random vault key is generated:

   ```bash
   openssl rand -hex 16
   ```

   This produces a secure, random 128-bit encryption key.

2. **Derive Key from Password**

   Your password is transformed into a strong cryptographic key using **PBKDF2**, a modern key derivation function that protects against brute-force attacks.

   The OpenSSL command:

   ```bash
   openssl enc -aes-256-cbc -salt -pbkdf2 -iter 200000 -pass pass:"$password"
   ```

   - `-aes-256-cbc`: Uses AES encryption (256-bit) in Cipher Block Chaining mode.
   - `-salt`: Generates a random salt stored in the ciphertext header.
   - `-pbkdf2 -iter 200000`: Applies PBKDF2 with 200,000 iterations to slow down brute-force attacks significantly.

3. **Encrypt (Wrap) Vault Key**

   Encrypt the vault key with your password-derived key:

   ```bash
   echo -n "$vault_key" | openssl enc -aes-256-cbc -salt -a -pbkdf2 -iter 200000 -pass pass:"$password"
   ```

   - The encrypted output (ciphertext) is Base64-encoded (`-a`) for storage.

4. **Decrypt (Unwrap) Vault Key**

   Recover your vault key with the correct password:

   ```bash
   echo "$wrapped" | openssl enc -d -aes-256-cbc -salt -a -pbkdf2 -iter 200000 -pass pass:"$password"
   ```

   If the password is correct, the original vault key is restored. If incorrect, decryption fails.


### Testing the code

```bash
#!/usr/bin/env bash
set -euo pipefail

pass="correcthorsebatterystaple"
vault_key=$(openssl rand -hex 16)

# Wrap with PBKDF2 + AES-CBC
wrapped=$(
  echo -n "$vault_key" | \
  openssl enc -aes-256-cbc -salt -a \
         -pbkdf2 -iter 200000 \
         -pass pass:"$pass"
)

echo "Original: $vault_key"
echo "Wrapped:  $wrapped"

# Unwrap with correct password
if recovered=$(
     echo "$wrapped" | \
     openssl enc -d -aes-256-cbc -salt -a \
            -pbkdf2 -iter 200000 \
            -pass pass:"$pass" 2>/dev/null
   ); then
  [[ "$recovered" == "$vault_key" ]] &&
    echo "✅ SUCCESS: key recovered correctly" ||
    echo "❌ FAIL: mismatch even with correct password"
else
  echo "❌ FAIL: decryption failed with correct password"
  exit 1
fi

# Attempt wrong password (no garbage will leak)
if recovered=$(
     echo "$wrapped" | \
     openssl enc -d -aes-256-cbc -salt -a \
            -pbkdf2 -iter 200000 \
            -pass pass:"wrongpass" 2>/dev/null
   ); then
  echo "⚠️ Unexpected: decrypted with wrong password!"
  exit 1
else
  echo "🔒 As expected: wrong password fails."
fi
```

---

### How to guarantee data hasn’t been tampered with?

Most systems ship OpenSSL (and even macOS’s LibreSSL) without AEAD (GCM) support in the CLI, so for maximum portability Vaultcli uses PBKDF2+AES-CBC.

If you want stronger tamper detection, you can add an HMAC of the ciphertext or use AEAD (AES-GCM) if available.

But for most users, password-wrapping with PBKDF2+AES-CBC is the most widely compatible and “good enough” in a single-user vault context.


