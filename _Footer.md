
؛ حالت VM8086
retin:
    Cli

    xor ax ، ax  
    mov es ، ax  
    کلمه mov [ es : 8 * 4 + 0 ]، گودال
    حرکت تبر ، سی  
    کلمه mov [ es : 8 * 4 + 2 ]، ax 

    حرکت تبر ، 0xb800  
    mov es ، ax  

    سیتی
    jmp $

گودال:
    INC بایت [ ES : 0 ]
    mov al ، 0x20  

تراز 4 
memmap
