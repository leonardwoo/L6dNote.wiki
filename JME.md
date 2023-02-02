# JME (JSON message encryption)

## Struct

### header

```
{"alg":"blk2b" "enc":"ag128"}
```

### payload

```
example any data
```

### signature

```
${alg} (
base64UrlEncode(header) + "." +
base64UrlEncode(payload),
alg-secret-OR-keypair
)
```

## Enc Key:

custom context

## Result:

```
"$" + base64UrlEncode(header) + "$" + base64UrlEncode(${enc}(payload, ${key})) + "$" + base64UrlEncode(signature)
```

## ALG(HASHwithSALT/xDSA):

- blk2b - blake2b
- rmd16 - ripemd160
- ed519 - ed25519

## ENC(AEADs):

- ag128 - aes128gcm
- ag256 - aes256gcm
- cc20p - chacha20poly1305
- xs20p - xsalsa20poly1305
