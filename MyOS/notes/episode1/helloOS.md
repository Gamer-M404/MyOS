# 第一个扇区引导程序

## 1.虚拟磁盘的创建

```
# 1.使用diskpart命令进入 diskpart界面
diskpart

# 2.使用create命令
create vdisk file=f:\dingst.vdh maximum=10 type=fixed

```
注意，要使用\， 用/会报错
![alt text](image.png)

## 2.编写扇区引导程序并编译

```
org 07c00h
mov ax, cs
mov ds, ax
mov es, ax
call Disp
jmp $
Disp:
    mov ax, BootMsg
    mov bp, ax
    mov cx, 16
    mov ax, 01301h
    mov bx, 000ch
    mov dl, 0
    int 10h
BootMsg: db "Hello, OS world"
times 510 - ($ - $$) db 0
dw 0xaa55

```

编译命令`nasm hello.asm -o ./bootLOADER.bin`

## 3.使用dd命令将.bin文件写入虚拟硬盘中

在linux环境下运行：`dd if=bootDINGST.bin of=dingst.vhd bs=512 count=1 conv=notrunc`

或者可以去下载windows版的dd.exe


## 4.最终的运行效果
![alt text](demo.png)