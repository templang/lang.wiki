### Global scope

As mentioned previously all the global scope declarations include constants, functions, etc. However, the actual program structure is meant to emulate a transaction. As such, it contains 2 main parts, inputs and outputs.

```lisp
(input 0
    0x0000000000000000000000000000000000000000000000000000000000000000 ; Coinbase tx hash
    0xFFFFFFFF ; Coinbase tx output#
    0x736B6E616220726F662074756F6C69616220646E6F63657320666F206B6E697262206E6F20726F6C6C65636E61684320393030322F6E614A2F33302073656D69542065685))

(output 0 0.101010
   (p2pkh 0x62e907b15cbf27d5425399ebf6f0fb50ebb88f18))
```
