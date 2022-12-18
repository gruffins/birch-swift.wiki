To enable encryption, you simply copy the public encryption key from your Birch dashboard and paste it into the initializer.

```swift
Birch.initialize("API_KEY", publicKey: "YOUR_PUBLIC_ENCRYPTION_KEY")
```

# General Architecture

![image](https://user-images.githubusercontent.com/381273/208305650-9a8623e1-1d13-4cdb-ab7e-ec3f2e94837f.png)

Birch uses 2048 bit RSA keys as well as AES256 to provide device level encryption.

1. The RSA private key is **ONLY** stored on the Birch server.
2. The RSA public key is installed on clients via `YOUR_PUBLIC_ENCRYPTION_KEY`. This value is simply a Base64 encoded version of the public key.
3. Symmetric encryption is used on the device to encrypt individual messages and the shared secret is **NEVER** written to disk.

Encrypted messages are saved to disk meaning a rooted device will not be able to read the log files. Only the server will be able to decrypt the logs since it is the only one with the RSA private key.

# Operations

1. When the logger starts, it creates a new AES256 key every time. **This key only lives in memory so there is no way to decompile an app to retrieve the key**.
2. The AES key is encrypted using the RSA public key and added to log message.
2. Each message will generate a new initialization vector (IV) for AES.
3. The IV is prepended to the byte array then the entire payload is Base64 encoded for delivery.
4. The encrypted AES key is also Base64 encoded and added to the payload.
5. The payload is transformed from 
```json
{
  "message": "hello",
  "timestamp": "2022-01-01T00:00:000Z"
}
```
to
```json
{
  "em": "Base64 encoded string",
  "ek": "Base64 encoded string"
}
```
6. When the server receives the logs, it decrypts the AES key using the RSA private key then decrypts the message using the AES key and the IV prepended to the payload.