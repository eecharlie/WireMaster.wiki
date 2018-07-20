Welcome to the WireMaster wiki!

# TODOS:

0. Get Travis CI build working
1. Wire up master send + slave receive examples from Arduino core Wire
2. Implement unit test (master) that sends 1 byte, requests byte, confirms match
3. Edit slave receive to blink LED + store for request all received bytes
4. Validate unit test with Arduino core Wire
5. Validate unit test with WireMaster (will need to implement send & receive for one-byte case)
6. Repeat (2) for multi-byte case.
7. Repeat (4) for multi-byte case.
8. Repeat (5) for multi-byte case. 

# POSSIBLE FEATURES:
* Internal error count with getter function, counts bus errors not otherwise reported by Wire API
* Special write() variant that waits for the bus to be clear; possibly with #define switch
* `#define` switches to allow any GPIO pins to be used for SDA and SCL
* Adjustable clock speed?