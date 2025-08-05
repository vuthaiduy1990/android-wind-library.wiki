## &#128204; Hash String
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

## &#128204; Encrypt and Decrypt with Symmetric Key
* `SecretKey CWCryptoUtils.generateSymmetricKey(@Nullable String seed, int keySize)`
* `byte[] CWCryptoUtils.encrypt(SecretKey secretKey, byte[] data)`
* `byte[] CWCryptoUtils.encrypt(byte[] secretKey, byte[] data)`
* `byte[] CWCryptoUtils.decrypt(SecretKey secretKey, byte[] encryptedData)`
* `byte[] CWCryptoUtils.decrypt(byte[] secretKey, byte[] encryptedData)`

Use AES (Cipher algorithm) and GCM (Galois/Counter Mode) 

#### Example-1: Use random Symmetric Key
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

#### Example-2: Encrypt/Decrypt with password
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

## &#128204; Encrypt/Decrypt with Asymmetric Key
* `KeyPair CWCryptoUtils.generateAsymmetricKey()`
* `PublicKey CWCryptoUtils.decodePubicKey(@NonNull byte[] data)`
* `PrivateKey CWCryptoUtils.decodePrivateKey(@NonNull byte[] data)`
* `byte[] CWCryptoUtils.encrypt(PublicKey publicKey, byte[] data)`
* `byte[] CWCryptoUtils.decrypt(PrivateKey privateKey, byte[] encryptedData)`

Use RAS (Cipher algorithm) and CBC (Cipher Block Chaining Mode)

#### Example-1: Generate asymmetric key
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

#### Example-2: Encrypt/Decrypt
```Java
// Generate random asymmetric key
KeyPair asymmetricKey = CWCryptoUtils.generateAsymmetricKey();

// Encrypt data with public key
byte[] originData = CWStreamUtils.stringToBytes("Color the wind");
byte[] encryptedData = CWCryptoUtils.encrypt(asymmetricKey.getPublic(), originData );

// Decrypt data with private key
// Only one with private key can decrypt your data
originData = CWCryptoUtils.decrypt(asymmetricKey.getPrivate(), encryptedData);

```

***


## &#128204; Encrypt/Decrypt with Asymmetric Key and Session Key

The mechanism is similar as HTTPs which provide high security connection and data transferring   
For example: If your friend want to send to you a private message
1. First, your friend create his `session key` then use your public key create a `encrypt session key`  
  Other and thief will not know about this `session key`  
2. Your friend send to you the `encrypted session key` to create a secure connection
3. Your friend then use `session key` to encrypt private message before sending to you  
  Note: use `session key` not encrypt session key 
3. You use your private key to decrypt `encrypted session key` that your friend send to you at step-2
4. The you use `session key` to decrypt encrypted private message  

If somehow, the thief can steal private message, he cannot decrypt it because he may not known the `encrypt session key` that your friend send to you.    
If somehow, the thief also can steal `encrypt session key`, he also cannot decrypt private message, because he does not know your `private key`.  
$\color{red}{\textsf{So, keep your private key carefully}}$   
$\color{red}{\textsf{You can secure your private key by encrypting it with an app key or password also}}$   

```Java
// Create your own app secret key which remains unchanged
// You should save this appKey to somewhere, for example, local file
String randomSeed = "BVST^&Y()I#)_MKLBNDB164T&^*Y)i0-r";
File appKeyFile = new File("/path/app-key-file");
SecretKey appKey = CWCryptoUtils.generateSymmetricKey(randomSeed, 16);
CWFileUtils.write(appKey.getEncoded(), appKeyFile);
```

```Java
// Generate asymmetric key (public/private key)
KeyPair asymmetricKey = CWCryptoUtils.generateAsymmetricKey();

// Store public key to file
CWFileUtils.write(asymmetricKey.getPublic().getEncoded(), publicKeyFile);

// For private key, use app secret key to encrypt then store to file
// Note: do not allow other people know the private key
byte[] encryptedPrivateKey = CWCryptoUtils.encrypt(appKeyFile , asymmetricKey.getPrivate().getEncoded());
CWFileUtils.write(encryptedPrivateKey, privateKeyFile);
```

```Java
// Create a random session key
SecretKey sessionKey = CWCryptoUtils.generateSymmetricKey("a random seed here", 16);

// Encrypt session key by by public key
// You should save session key somewhere and do not allow other people to know about it
byte[] encryptSessionKey = CWCryptoUtils.encrypt(publicKey, sessionKey.getEncoded());
CWFileUtils.write(encryptSessionKey , sessionKeyFile);
```

```Java
// 4. encrypt the text using session key
byte[] originText = CWStreamUtils.stringToBytes("Color the wind");
byte[] encryptedText = CWCryptoUtils.encrypt(sessionKey.getEncoded(), originText);
```

```Java
// 5. For decryption: we need the following keys:
// +++ app secret key
// +++ encrypted private key
// +++ encrypted session key

// First We decrypt private key using app secret key first
byte[] privateKeyByte = CWCryptoUtils.decrypt(appKeyFile, CWFileUtils.read(privateKeyFile))
PrivateKey privateKey = CWCryptoUtils.decodePrivateKey(privateKeyByte);

// Secondly, we decrypt session key using private key
byte[] decryptedSessionKey = CWCryptoUtils.decrypt(privateKey, CWFileUtils.read(sessionKeyFile));

// Thirdly, we decrypt data using session key
originText= CWCryptoUtils.decrypt(decryptedSessionKey, encryptedText);

```

***


## &#128204; Same crypto logic with IOS Swift

If you develop IOS app also and want to sync data with Android app, the encrypt/decrypt logic in both system must be same.  
You can refer encrypt/decrypt code with IOS Swift here

```Swift
public final class CWCryptoUtils {
    /**
     * Convert string to hash using specific algorithm
     * Available algorithm
     * https://docs.oracle.com/javase/9/docs/specs/security/standard-names.html#messagedigest-algorithms
     * <pre>
     *     MD2, MD5
     *     SHA-1, SHA-224, SHA-256, SHA-384, SHA-512, SHA-512/224, SHA-512/256
     *     SHA3-224, SHA3-256, SHA3-384, SHA3-512
     * </pre>
     *
     * @param text      original string
     * @param algorithm algorithm
     * @return hash string
     */
    public class func sha256String(_ text: String) -> String {
        let sourceData = text.data(using: .utf8)!
        return SHA256.hash(data: sourceData).compactMap { String(format: "%02x", $0) }.joined();
    }
    
    public class func sha256Bytes(_ text: String) -> Data {
        let sourceData = text.data(using: .utf8)!
        return SHA256.hash(data: sourceData).withUnsafeBytes({
            return Data(Array($0))
        })
    }

    public class func generateSymmetricKey(keySize: Int) -> Data {
        let symmetricKey = SymmetricKey(size: .init(bitCount: keySize * 8))
        return symmetricKey.withUnsafeBytes {
            return Data(Array($0))
        }
    }
    
    public class func encrypt(_ secretKey: Data, _ plain: Data) throws -> Data {
        // Generate initialization vector.
        // For GCM a 12 byte random byte-array is recommend by NIST because it’s faster and more secure
        let nonce = generateSymmetricKey(keySize: 12)
        
        // Encrypt data by using AES with GCM (Galois/Counter Mode)
        // Because GCM provides authentication and also slightly faster than CBC
        // since it uses hardware acceleration
        let secretkey = SymmetricKey(data: secretKey)
        let sealedBox = try AES.GCM.seal(plain, using: secretkey, nonce: AES.GCM.Nonce(data: nonce))
        return sealedBox.combined! // none(12 bytes) + cipher text + tag (16 bytes)
    }
    
    public class func decrypt(_ secretKey: Data, _ cipherData: Data) throws -> Data {
        let count = cipherData.count
        if count > 28 {
            let key = SymmetricKey(data: secretKey)
            let nonce = cipherData.subdata(in: Range(0...11))
            let cipherText = cipherData.subdata(in: Range(12...(count-17)))
            let tag = cipherData.subdata(in: Range((count-16)...count-1))
            let sealedBoxRestored = try! AES.GCM.SealedBox(nonce: AES.GCM.Nonce(data: nonce), ciphertext: cipherText, tag: tag)
            return try AES.GCM.open(sealedBoxRestored, using: key)
        } else {
            return CWStreamUtils.stringToBytes("")
        }
    }
}
```