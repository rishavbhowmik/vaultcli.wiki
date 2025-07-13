**Vaultcli** never encrypts your secrets directly with your password. Instead, it uses your password to *protect* a randomly generated vault key — **key wrapping**. It allows password changes or key rotation without re-encrypting all your data.

### **How it works (with OpenSSL)**

1. **Generate encryption key for the vault**

   ```bash
   openssl rand -hex 16
   ```

   This produces random 128-bit encryption key.

2. **Wrap the encryption key with a password**

   Password(manually entered) is transformed into a strong cryptographic key using **PBKDF2**, a modern key derivation function that protects against brute-force attacks.

   ```bash
   openssl enc -aes-256-cbc -salt -pbkdf2 -iter 200000 -pass pass:"$password"
   ```

   - `-aes-256-cbc`: Uses AES encryption (256-bit) in Cipher Block Chaining mode.
   - `-salt`: Generates a random salt stored in the ciphertext header.
   - `-pbkdf2 -iter 200000`: Applies PBKDF2 with 200,000 iterations to slow down brute-force attacks significantly.

   Encrypt the vault key with the password-derived key:

   ```bash
   vault_key=$(openssl rand -hex 16)
   echo "$vault_key" | openssl enc -aes-256-cbc -salt -a -pbkdf2 -iter 200000 -pass pass:"$password"
   ```

4. **Unwrap the encryption key**

   Recover your vault key with the correct password:

   ```bash
   echo "$wrapped" | openssl enc -d -aes-256-cbc -salt -a -pbkdf2 -iter 200000 -pass pass:"$password"
   ```

   If the password is correct, the original vault key is restored. If the passowrd is incorrect, decryption fails .


### Testing the code

```bash
pass="correcthorsebatterystaple"
key=$(openssl rand -hex 16)

# Wrap with PBKDF2 + AES-CBC
wrapped_key=$(
  echo "$key" | \
  openssl enc -aes-256-cbc -salt -a \
         -pbkdf2 -iter 200000 \
         -pass pass:"$pass"
)

echo "Key: $key"
echo "Wrapped:  $wrapped_key"

unwrapped_key=$(
    echo "$wrapped_key" | \
    openssl enc -d -aes-256-cbc -salt -a \
        -pbkdf2 -iter 200000 \
        -pass pass:"$pass" 2>/dev/null
)
echo "UnWrapped: $unwrapped_key"

# Try unwrap with invalid wrapped key (We use this to check if password entered is correct)
result=$(
    echo "some_invalid_wrapped_key" | \
    openssl enc -d -aes-256-cbc -salt -a \
        -pbkdf2 -iter 200000 \
        -pass pass:"$pass" 2>/dev/null
)
echo "Result(should be empty): $result"
```

---

### How to guarantee data hasn’t been tampered with?

Most systems ship OpenSSL (and even macOS’s LibreSSL) without AEAD (GCM) support in the CLI, so for maximum portability Vaultcli uses PBKDF2+AES-CBC.

If you want stronger tamper detection, you can add an HMAC of the ciphertext or use AEAD (AES-GCM) if available.

But for most users, password-wrapping with PBKDF2+AES-CBC is the most widely compatible and “good enough” in a single-user vault context.


