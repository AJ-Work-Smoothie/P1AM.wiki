SPI should be able to be used by other devices while using the P1AM and accompanying modules. Each time the P1 communicates with the base controller, it begins SPI, does a transaction, then ends SPI. The SPI bus is now free to talk to other things. Indeed, you can use it to communicate with other devices, however there is a problem. Any other device you add to the SPI line cannot pass `P1AM::init()`. I've only gotten SPI to work with my other devices if I power them up *after* the P1AM modules sign on; this of course is problematic. **Obviously "NO" isn't an answer. Let's fix this.**

### How P1 modules sign-on

> **Note** || **`int` on SAMD21 boards has a length of 4 bytes.**

To the best of my understanding so far, the sign on process follows this sequence: *line numbers are added for convenience*

1. In *Module_List.h -->L28* we have a structure defined, and an array of `moduleProps` objects created called `mdb[]`. This contains all the information regarding the modules, their ID numbers, input/output bytes, string name etc.
2. At the beginning of `P1AM::init()` we have all the same variables that were in `moduleProps` created except; `union moduleIDs` is used to create a `byte` & `int` pointer that will eventually become an array, and will convert bytes received from SPI into integers. 
3. *L76 of P1AM.cpp->* `slots = spiSendRecvByte(DUMMY);` // `0xFF` is sent to the base controller, which runs its own code and responds with the number of modules and assigns it to slots.
4. *L95-96->* `modules.IDs = (uint32_t *)malloc(4*slots);` & `modules.byteArray = (uint8_t *)malloc(4*slots);` // reserves memory for the module IDs. 
5. *L99->* `spiSendRecvBuf(modules.byteArray,slots*4,1);` // Then we send a byte buffer of `4*slots` into the `spiSendRecvBuf` function so it can fill that buffer with a byte array of 4 for each module.
6. `modules.byteArray` should now be filled with the IDs of each module, each having a unique ID that is 4 bytes long.
7. *L104->* `while (modules.IDs[i] != mdb[dbLoc].moduleID)` // The first thing to understand here is that we are converting the 4 stored bytes in `modules.byteArray` into an int simply by calling `modules.IDs` because they were created using `union`. So if we read up to as many slots as we have, we'll get back the 4 byte (`int`) ID value of each slot.  

Now that we understand how each module signs on, it's time do some modifying so that we can add our own SPI module. 

### Modifying the code for our own module

1. In *Module_List.h* let's create another module entry for our DIY module, mine will be called VVOM for Variable Voltage Output Module(arbitrary). My module will have 4 channels that will output voltage anywhere from 1.5V to 22V. We're going to find that `moduleProps` struct and insert this line:
`{0x0A051417, 0, 0, 0, 0, 0, 0, 0, "P1-VVOM"},	//P1-VVOM`. The address of my module is simply today's date (arbitrary). The rest of the parameter are 0, because they will be unused by anything in the P1AM library. 
2. The next thing to do is figure out how to add our module to slot count. The slot count currently comes from the base module via an SPI request. We can't tell the base module we have more modules, but we can simply add + 1 to the slot count. Slot count is how many slots there are and is NOT 0 indexed. 
