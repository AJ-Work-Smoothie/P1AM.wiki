SPI should be able to be used by other devices while using the P1AM and accompanying modules. Each time the P1 communicates with the base controller, it begins SPI, does a transaction, then ends SPI. The SPI bus is now free to talk to other things. Indeed, you can use it to communicate with other devices, however there is a problem. Any other device you add to the SPI line cannot pass `P1AM::init()`. I've only gotten SPI to work with my other devices if I power them up *after* the P1AM modules sign on; this of course is problematic. **Obviously "NO" isn't an answer. Let's fix this.**

> **Note** || **`int` on SAMD21 boards has a length of 4 bytes.**

To the best of my understanding so far, the sign on process follows this sequence: 

1. *L76 of P1AM.cpp* `slots = spiSendRecvByte(DUMMY);` -> `0xFF` is sent to the base controller, which runs its own code and responds with the number of modules and assigns it to slots. 
2. *L99* `spiSendRecvBuf(modules.byteArray,slots*4,1);` -> Then we send a buffer of `4*slots` into the `spiSendRecvBuf` function so it can fill that buffer with a byte array of 4 for each module, which needs to match an entry in the struct `moduleProps` in `Module_List.h`
3. 