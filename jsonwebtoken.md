**jwt.sign(payload, secretOrPrivateKey, [options, callback])**
(Asynchronous) If a callback is supplied, the callback is called with the **err ** or the **JWT**.

(Synchronous) Returns the **JsonWebToken **as string

**payload **could be an object literal, buffer or string representing valid **JSON**. Please note that exp or any other claim is only set if the payload is an object literal. Buffer or string payloads are not checked for **JSON validity**.

**secretOrPrivateKey **is a string, buffer, or object containing either the secret for **HMAC **algorithms or the **PEM ** encoded private key for RSA and ECDSA. In case of a private key with passphrase an object { key, passphrase } can be used (based on crypto documentation), in this case be sure you pass the algorithm option.

### options:

**algorithm **(default: HS256)
**expiresIn**: expressed in seconds or a string describing a time span zeit/ms. Eg: 60, "2 days", "10h", "7d". A numeric value is interpreted as a seconds count. If you use a string be sure you provide the time units (days, hours, etc), otherwise milliseconds unit is used by default ("120" is equal to "120ms").
**notBefore**: expressed in seconds or a string describing a time span zeit/ms. Eg: 60, "2 days", "10h", "7d". A numeric value is interpreted as a seconds count. If you use a string be sure you provide the time units (days, hours, etc), otherwise milliseconds unit is used by default ("120" is equal to "120ms").
**audience**
**issuer**
**jwtid**
**subject**
**noTimestamp**
**header**
**keyid**
**mutatePayload**: if true, the sign function will modify the payload object directly. This is useful if you need a raw reference to the payload after claims have been applied to it but before it has been encoded into a token.
If payload is not a buffer or a string, it will be coerced into a string using JSON.stringify.

There are no default values for expiresIn, notBefore, audience, subject, issuer. These claims can also be provided in the payload directly with exp, nbf, aud, sub and iss respectively, but you can't include in both places.

Remember that exp, nbf and iat are NumericDate, see related Token Expiration (exp claim)

The header can be customized via the options.header object.

Generated jwts will include an iat (issued at) claim by default unless **noTimestamp **is specified. If iat is inserted in the payload, it will be used instead of the real timestamp for calculating other things like exp given a timespan in options.expiresIn.