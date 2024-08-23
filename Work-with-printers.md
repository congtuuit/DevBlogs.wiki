# DEV Notes
## 1. How to open cash drawer via a printer
Open a cash drawer via a printer in an Android application, you typically send an ESC/POS command to the printer. We can send the byte data to printer to open cash drawer.

`byte[] openCashDrawerCommand = new byte[]{0x1B, 0x70, 0x00, 0x19, (byte) 0xFA};`