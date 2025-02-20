# Bus-level protocol

Communication between the Wiser EM5 and the gateway/wall display is carried out over a serial bus at Terminals 3 & 4 on the Wiser EM5
This bus presents the following features:
* 24V DC, non-polarized
* Ability to supply power for the wall display, or an isolated serial interface in the gateway
* Non-isolated from mains, non SELV ⚠️
* UART-type serial bus at 9600 baud, 8 bits data, no parity, 1 stop bit (24V recessive, ~0V dominant)
* MODBUS RTU protocol

The gateway (or wall display) initiates communication, while the EM5 is a bus peripheral: in the absence of the gateway, no communications is observed on the bus. The MODBUS address of EM5 is **0x7F**.

The MODBUS RTU communication employs function codes 0x03 (read multiple holding registers) and 0x10 (write multiple holding registers). Data is transfered big-endian on the bus (most significant byte first)

In order to reverse-engineer the protocol and map out the register functions, the communications between the EM5 and an EER31800 were recorded and analyzed.

# Example messages

The instantaneous measured power (in W) for each of the 5 CT circuits is queried using the following MODBUS command:

`7F 03 08 02 00 05 2C 77`

The response is formatted as:

`7F 03 0A [CT1: 2 bytes] [CT2: 2 bytes] ... [CT5: 2 bytes] [CRC: 2 bytes]`

The total energy (in Wh) for each of the 5 circuits is queried using:

`7F 03 07 D2 00 0A 6E 9E`

The response is formatted as:

`7F 03 14 [CT1: 4 bytes] ... [CT5: 4 bytes] [CRC]`

# References
* MODBUS RTU function codes

https://ozeki.hu/p_5873-modbus-function-codes.html