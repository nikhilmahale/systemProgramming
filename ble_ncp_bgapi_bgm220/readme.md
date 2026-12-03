Tested using standalone commander the request response were successful

PINTOOL
PA05 USART1_TX
PA06 USART1_RX
PA07 USART1_RTS
PA08 USART1_CTS

Firmware
Use bt_ncp_2.hex

Bootloader
Use bootloader-uart-bgapi.hex

Testlog
sl_bt_system_get_identity_address()
Class name: system
Command name: get_identity_address
BGAPI binary:
0x20000115

sl_bt_rsp_system_get_identity_address(0, 60:A4:23:C9:92:1A, 0)
Class name: system
Command name: get_identity_address
Result: No Error (0x00)
Parameters:
address: 60:A4:23:C9:92:1A
type: 0
BGAPI binary:
0x2009011500001A92C923A46000

sl_bt_system_get_version()
Class name: system
Command name: get_version
BGAPI binary:
0x2000011B

sl_bt_rsp_system_get_version(0, 10, 1, 2, 0, 50397187, 3916578480)
Class name: system
Command name: get_version
Result: No Error (0x00)
Parameters:
major: 10
minor: 1
patch: 2
build: 0
bootloader: 50397187
hash: 3916578480
BGAPI binary:
0x2012011B00000A0001000200000003000103B03E72E9
