**کایته

https://github.com/unicorn.png
لی
ست
use16
org 0x100

٪ شامل  "consts.asm"

    ؛ ثبت نام های لازم
    حرکت تبر ، سی  
    mov [ task + TASK_CS ]، ax  
    حرکت تبر ، retn 
    mov [ task + TASK_IP ]، ax  
    ویدئویی تبر ، DS  
    mov [ task + TASK_DS ]، ax  
    حرکت تبر ، اس اس  
    mov [ task + TASK_SS ]، ax  
    mov [ task + TASK_SP ]، sp  

    ؛ کارت حافظه را از بایوس دریافت کنید
    mov di ، memmap 
    xor ebx ، ebx  
    mov edx ، 0x534d4150  
memloop:
    mov ecx ، 24  
    ویدئویی EAX ، 0xe820  
    int 0x15 
    JC .done
    اضافه دی ، 24  
    تست ebx ، ebx  
    jnz memloop
.انجام شده:

    ؛ تنظیم gdt offset را در gdtr تنظیم کنید
    موزیلا eax ، ds  
    shl eax ، 4  
    اضافه کردن eax ، gdt 
    mov [ gdtr.offset ]، eax  

    ؛ بارگیری gdt برای آماده شدن برای ورود به حالت محافظت شده
    Cli
    lgdt [ gdtr ] 

    ؛ فعال کردن حالت محافظت شده
    mov eax ، cr0  
    یا ال ، 1  
    mov cr0 ، eax  

    ؛ ما فقط می توانیم به 16 بیتی IP در حالی که در کد 16 بیتی است پرش کنیم، بنابراین ما نیاز داریم
    ؛ یک تریپولین زیر مارک 64 کیلو بایت قرار دهید که نزدیک به ما پرش می کند
    ؛ کد حفاظت شده

    ؛ بار اول gs، بنابراین ما می توانیم 0x0 فاز مرجع
    حرکت تبر ، SEG_KDATA 
    ویدئویی GS ، تبر  

    ؛ ذخیره مقدار 0x0 در Eax
    mov eax ، [ gs : 0 ]  

    ؛ تارپولین را به 0x0 ارسال کنید
    eb eb ، [ تارپولین ]  
    mov [ gs : 0 ]، ebx  

    ؛ آدرس pmode را محاسبه کنید و در ebp ذخیره کنید
    eb eb ، cs  
    shl ebp ، 4  
    اضافه کردن ebp ، pmode 

    ؛ پرش به ترامپولین که نزدیک به پریدن به ebp
    jmp SEG_KCODE: 0

؛ در اینجا کجا هسته هسته محافظت شده به زمانی که ما در حال بازگشت است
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
    خارج از 0x20 ، علی  
    عصبانیت

gdtr:
    dw gdt.end - gdt - 1 
.انحراف:
    dd 0 

gdt:
    ؛ ورود 0x00: null
    DQ 0 
    ؛ ورودی 0x08: کد
    dw 0xffff ؛ محدود 0xfffff، 0:15 
    dw 0x0000 ؛ پایه 0، 0:15 
    db 0x00    ؛ پایه 0، 16:23 
    db 0x9a    ؛ در حال حاضر | کد | rx 
    db 0xcf    ؛ 32 بیتی، 4 کیوبیت دانه بندی، محدودیت 0xfffff 16:19 
    db 0x00    ؛ پایه 0، 24:31 
    ؛ ورود 0x10: داده ها
    dw 0xffff ؛ محدود 0xfffff، 0:15 
    dw 0x0000 ؛ پایه 0، 0:15 
    db 0x00    ؛ پایه 0، 16:23 
    db 0x92    ؛ در حال حاضر | داده ها | RW 
    db 0xcf    ؛ 32 بیتی، 4 کیوبیت دانه بندی، محدودیت 0xfffff 16:19 
    db 0x00    ؛ پایه 0، 24:31 
.پایان:

؛ ما اکنون در حالت 32 بیتی قرار داریم و باید مستقل از موقعیت باشد
use32 استفاده کنید

٪ define  ADDR (addr) ( ebp + (addr) - pmode) 

ترامپالین:
    jmp ebp 
.پایان:

pmode:
    ؛ باز انتخاب گزینه های بخش
    mov bx ، SEG_KDATA 
    mov ds ، bx  
    mov es ، bx  
    ویدئویی FS ، BX  
    mov ss ، bx  
    ؛ gs قبلا بارگذاری شده است

    ؛ مقدار قبلی 0x0 را بازگردانید
    mov [ 0 ]، eax  

    ؛ پیدا کردن شروع بالا
    lea esi ، [ ADDR (kernelcode) ]  
    ویدئویی EDI ، KERNEL_PHYS_BASE 
    ویدئویی ECX ، kernelcode.end - kernelcode 
    نماینده مجلس 

    ؛ ebp هنوز نشانی از pmode است
    ؛ اضافه کردن کار به آن جبران شده است به طوری که هسته می دهد اشاره گر داده های کار در ebp
    اضافه EBP ، وظیفه - pmode 

    mov eax ، KERNEL_PHYS_BASE 
    jmp eax 

کد هسته:
    انکین "subsumek.bin" 
.پایان:

تراز 4 
وظیفه: زمان TASK_SIZE db 0
تراز 4 
memmap: