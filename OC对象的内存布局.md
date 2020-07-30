一个实例就是一个8字节的指针（实际分配了16字节）    
```c
struct objc_object {
private:
    isa_t isa;
}
```
`实例对象的内存布局：isa指针和变量。变量包含base和sub的ivar，对于基础数据类型，直接存的是ivar的值，其他则存的是指针。`
```c
struct objc_class : objc_object {
    // Class ISA;
    Class superclass; 	// 父类引用
    cache_t cache;		// 用来缓存指针和虚函数表
    class_data_bits_t bits; // class_rw_t 指针加上 rr/alloc 标志
}
```
`类对象的内存布局：isa指针、指向super class的指针、方法cache、data`

```c
(lldb) p &memObj3
(MemoryAlignObj **) $9 = 0x00007ffee62c20e8
(lldb) p &memObj2
(MemoryAlignObj **) $10 = 0x00007ffee62c20f0
(lldb) p &memObj1
(MemoryAlignObj **) $11 = 0x00007ffee62c20f8
(lldb) p &memObj0
(MemoryAlignObj **) $12 = 0x00007ffee62c2100
(lldb) p memObj3
(MemoryAlignObj *) $13 = 0x00006000020b7ac0
(lldb) p memObj2
(MemoryAlignObj *) $14 = 0x00006000020b7aa0
(lldb) p memObj1
(MemoryAlignObj *) $15 = 0x00006000020b7a80
(lldb) p memObj0
(MemoryAlignObj *) $16 = 0x00006000020b7a60
```
`修改内存中的值：`
`x代表memory read，第二个3代表打印3份，第三个x代表以16进制打印，第四个g代表每一份8个字节输出`
```c
(lldb) x/3xg memObj0
0x6000020b7a60: 0x0000000109944d68 0x0000000000000065
0x6000020b7a70: 0x00000001099410d8
(lldb) memory write 0x6000020b7a68 12
(lldb) po memObj0.intAssign
18
```