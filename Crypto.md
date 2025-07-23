### Hash String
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

Support more algorithm, for example, SHA3-224, SHA3-256, SHA3-384, SHA3-512, etc.  
```