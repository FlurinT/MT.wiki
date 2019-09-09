example: https://github.com/erdtman/cose-js/blob/master/examples/sign.js

cose.sign.verify throws an error on signature missmatch

this package uses https://github.com/indutny/elliptic for signature keys

Own example:
const EC = require('elliptic').ec

let ec = new EC('p256').genKeyPair()

console.log('Private   ' + 

console.log('Public X  '+ )

console.log('Public Y  '+ )

const signer = {

  'key': {

    'd': Buffer.from(ec.getPrivate().toString('hex')), 'hex')

  }};

const verifier = {

        'key': {

          'x': Buffer.from(ec.getPublic().getX().toString('hex'), 'hex'),
          'y': Buffer.from(ec.getPublic().getY().toString('hex'), 'hex')
        
}}; 