![](https://github.com/mayzh01/somethingWIthObjc/blob/master/main.png)  
aobj:<AAObj: 0x101e018c0>.   
bobj:<BBObj: 0x101e005a0>.   
aaCls:<AAObj: 0x7ffeefbff548>.    
bbCls:<BBObj: 0x7ffeefbff540>.    
aobj是一个在栈上的临时变量，内存地址为0x7ffeefbff558，其内存储的是一个AAObj的实例对象指针0x101e018c0。实例对象指针0x101e018c0内存储的是0x1D80010000141D（实例对象isa），从实例对象的isa经过运算0x1D80010000141D & 0x00007ffffffffff8 得到类对象指针 0x100001418。类对象指针0x100001418内存储了0x1D8001000013F1，是类对象的isa。     

aaCls是一个在栈上的临时变量，内存地址为0x7ffeefbff548，其内存储的是一个AAObj的类对象指针0x100001418。类对象指针0x100001418内存储的是0x1D8001000013F1（类对象isa），类对象isa经过运算0x1D8001000013F1&&0x00007ffffffffff8得到指向根元类对象的指针0x1000013F0（shiftcls），0x1000013F0是指向根元类对象的指针，这个指针内的内容是0x1D800100B520F1（根元类对象，同时也是根元类isa）.     

![quan](https://github.com/mayzh01/somethingWIthObjc/blob/master/AAObjBBObjClassAndMeta.png)