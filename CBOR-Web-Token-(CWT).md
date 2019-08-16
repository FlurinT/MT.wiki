used package for this project: https://github.com/netnexus/node-cborwebtoken

this package further uses following packages:
https://github.com/erdtman/cose-js (COSE)
http://hildjj.github.io/node-cbor/ (CBOR)

In the current version of the CWT package only "SHA-256_64" of the COSE module is supported while it would support more.

The module consists of a class that needs to get instantiated:
let cwtClass = require('@netnexus/node-cborwebtoken').Cborwebtoken
let cwt = new cwtClass()

Example of "node-cborwebtoken":
    async mac(payload, secret) {
        const mappedPayload = **cbor**.encode(this.translateClaims(payload));
        const buf = await **cose**.mac.create({ p: { alg: "SHA-256_64" } }, mappedPayload, { key: secret });
        return Buffer.concat([Cborwebtoken.CWT_TAG, buf]).toString("base64");
    }

