
# GDT Register

GDTR is a special register(system register) in x86 CPU that holds the address and size of the GDT, enabling the CPU to access segment descriptors (GDT can be located anywhere in memory).
  

## Layout
|LIMIT(16)|----BASE(32)----|

It's a 48bit register. The lower 16 bits specify gdt's size and the upper 32 bits specify the base address in memory. 

# loading GDTR
to load the gdtr, the instruction LGDT is used
``` assembly
lgdt [gdtr]
```

# How the CPU uses it

When the value of the selector is changed, cpu gets the base address of gdt from GDTR.
Then it finds the descriptor with the index obtained from the segment selector. 
After getting the descriptor, CPU compares values between DPL of the descriptor and RPL of the segment selector. 
If the values are equal, CPU caches the descriptor in the segment register.

DPL : descriptor privilege level

RPL : Requested Privilege Level

# Segment registers ( == segment selector) 
The segment registers point their segment. 
In real mode, they point their segment base's address directly.
But in protected mode, the 16 bit register contains the value of the segment selector.
  
## Layout

- Index(13bit)
- TI(1bit: gdt or ldt)
- RPL(2bit) privilege

## Types

- CS : Code (getting commands)
- DS : Data  (read / write data)
- SS : stack (stack push/pop)
- ES : extra (extra data)
- FS : F segment (global data tls ...)
- GS : G segment (global data - kernel)

## The values of each segment registers 

CS:0x08 (코드 세그먼트)

├── Type = Code (실행만 가능)

├── 읽기/쓰기 불가능 → 코드 수정 방지

└── DPL=0 (커널 전용)

 
DS:0x10 (데이터 세그먼트)  

├── Type = Data (읽기/쓰기 가능)

└── 코드 실행 불가능

- DS == SS == ES == FS == GS == 0x10 (in flat memory model) 

## Descriptor Cache
The cache for each selectors (CS, SS, DS, ES, FS, GS) include descriptor type, access rights, base and limit.
(gpt said it's inside of the registers)




[wikibooks](https://en.wikibooks.org/wiki/X86_Assembly/Global_Descriptor_Table)
[descriptor cache](https://wiki.osdev.org/Descriptor_Cache)