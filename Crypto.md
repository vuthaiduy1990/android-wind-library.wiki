## Hash String
* `String CWCryptoUtils.hash(String text, String algorithm)`
* `byte[] CWCryptoUtils.hashBytes(String text, String algorithm)`
* `String CWCryptoUtils.md5(String text)`
* `String CWCryptoUtils.sha1(String text)`
* `String CWCryptoUtils.sha256(String text)`
* `String CWCryptoUtils.sha512(String text)`
```java
CWCryptoUtils.hash("Color the wind", "SHA-256");
CWCryptoUtils.sha256("Color the wind");
output: "21ef89dc33427369adf65ef11b283a314d741e1b05465bc0aee133dbdf4a0697" 
```
Support more algorithm, for example, `SHA3-224, SHA3-256, SHA3-384, SHA3-512, etc.`  
See more at `https://docs.oracle.com/javase/9/docs/specs/security/standard-names.html#messagedigest-algorithms`
  

***

## Encrypt and Decrypt with Symmetric Key
* `SecretKey CWCryptoUtils.generateSymmetricKey(@Nullable String seed, int keySize)`
* `byte[] CWCryptoUtils.encrypt(SecretKey secretKey, byte[] data)`
* `byte[] CWCryptoUtils.encrypt(byte[] secretKey, byte[] data)`
* `byte[] CWCryptoUtils.decrypt(SecretKey secretKey, byte[] encryptedData)`
* `byte[] CWCryptoUtils.decrypt(byte[] secretKey, byte[] encryptedData)`

Use AES (Cipher algorithm) and GCM (Galois/Counter Mode) 

#### Example-1:
```Java
// Generate a random secret Symmetric Key with random seed
String seed = "v56JBdk75^&*GU156OJ^*(x"; 
byte[] secretKey = CWCryptoUtils.generateSymmetricKey(seed, 16).getEncoded();

// You can store this key somewhere for encrypt and decrypt. For example, save to file
CWFileUtils.write(secretKey, new File("/path/filename));

// Encrypt data
String originText = "Color the wind";
byte[] encrypted = CWCryptoUtils.encrypt(secretKey, CWStreamUtils.stringToBytes(originText));

// Store encrypt data to somewhere, for example, local file
CWFileUtils.write(encrypted, new File("/path/encrypt-file-name"));

// For reading data from file
byte[] encrypted = CWFileUtils.read(new File("/path/encrypt-file-name"));

// Decrypt data
byte[] decrypted = CWCryptoUtils.decrypt(secretKey, encrypted);
originText = CWStreamUtils.bytesToString(decrypted);
```

#### Example-2:
```Java
// Generate secret key based on your password
String password = "your stupid password"; 
byte[] secretKey = CWCryptoUtils.hashBytes(password, "SHA-256");

// You can store this key somewhere for encrypt and decrypt. For example, save to file
CWFileUtils.write(secretKey, new File("/path/filename));

// Encrypt data
String originText = "Color the wind";
byte[] encrypted = CWCryptoUtils.encrypt(secretKey, CWStreamUtils.stringToBytes(originText));

// Decrypt data
byte[] decrypted = CWCryptoUtils.decrypt(secretKey, encrypted);
```


***

## Encrypt and Decrypt with Asymmetric Key
* `KeyPair CWCryptoUtils.generateAsymmetricKey()`
* `PublicKey CWCryptoUtils.decodePubicKey(@NonNull byte[] data)`
* `PrivateKey CWCryptoUtils.decodePrivateKey(@NonNull byte[] data)`
* `byte[] CWCryptoUtils.encrypt(PublicKey publicKey, byte[] data)`
* `byte[] CWCryptoUtils.decrypt(PrivateKey privateKey, byte[] encryptedData)`

Use RAS (Cipher algorithm) and CBC (Cipher Block Chaining Mode)

#### Generate asymmetric key
```Java
KeyPair asymmetricKey = CWCryptoUtils.generateAsymmetricKey();

// Save public key to file and decode public key from file
File pubKeyFile = new File("/path/public-key-file");
CWFileUtils.write(asymmetricKey.getPublic().getEncoded(), pubKeyFile );
PublicKey publicKey = CWCryptoUtils.decodePubicKey(pubKeyFile );

// Save private key to file and decode public key from file
File privateKeyFile = new File("/path/private-key-file");
CWFileUtils.write(asymmetricKey.getPrivate().getEncoded(), privateKeyFile );
PrivateKey privateKey = CWCryptoUtils.decodePrivateKey(privateKeyFile );
```

#### Example-1: Encrypt/Decrypt with asymmetric key
```Java
// Generate random asymmetric key
KeyPair asymmetricKey = CWCryptoUtils.generateAsymmetricKey();

// Encrypt data with public key
String originData = "Color the wind";
byte[] encryptedData = CWCryptoUtils.encrypt(asymmetricKey.getPublic(), originData );

// Decrypt data with private key
// Only one with private key can decrypt your data
originData = CWCryptoUtils.decrypt(asymmetricKey.getPrivate(), encryptedData);

```
