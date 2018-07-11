Deploy


## First Steps
truffle

     1. mkdir SampleHelloWord
        cd SampleHelloWord

     2. truffle init

## Second Steps
atom

     1.open the atom
     2.open the SampleHelloWord in atom

## Third steps
edit the truffle.js

     module.exports = {
       networks: {
           development: {
                  host:"localhost",
                  port:8545,
                  network_id:"*"  // 匹配任何network id
              }
         }
     };



