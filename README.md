# Message-display-using-UART-in-CLCD-display
This project demonstrates how to interface a CLCD with an ESP32 microcontroller using UART communication. The microcontroller sends data to the CLCD via UART(Universal Asynchronous Receiver and Transmitter), and the CLCD ( Character/Customized Liquid Crystal Display) displays the received message.
Features:
UART communication
CLCD interface
simple and easy-to-use code
Hardware Requirements:
Microcontroller (i.e., ESP32 DEV WROOM kit)
CLCD (16X2)
UART module
Code structure:
setup(): Initializes UART and CLCD
loop(): Sends data to CLCD via UART and displays the message.
