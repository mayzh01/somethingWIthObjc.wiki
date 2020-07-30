const uint8_t *class_getIvarLayout(Class cls)    
const uint8_t *class_getWeakIvarLayout(Class cls)    



```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, assign) char charAssign;
@end
```
     
```c
- (void)printIvarLayout:(Class)cls {

    printf("ivarName list:\n");
    unsigned int count;
    Ivar *list = class_copyIvarList(cls, &count);
    for (int i = 0; i < count; i++) {
        Ivar ivar = list[i];
        const char * ivarName = ivar_getName(ivar);
        printf("%s\n", ivarName);
    }


    printf("strong ivar layout:\n");
    const uint8_t *array_s = class_getIvarLayout(cls);
    int i = 0;
    if (array_s) {
        uint8_t value_s = array_s[i];
        while (value_s != 0x0) {
            printf("\%cx%02x\n", '0', value_s);
            value_s = array_s[++i];
        }
    }

    printf("weak ivar layout:\n");
    const uint8_t *array_w = class_getWeakIvarLayout(cls);
    int j = 0;
    if (array_w) {
        uint8_t value_w = array_w[j];
        while (value_w != 0x0) {
            printf("\%cx%02x\n", '0', value_w);
            value_w = array_w[++j];
        }
    }
}
```

InstanceSize:32     
ivarName list:     
_charAssign     
_intAssign     
_stringCopy1     
_stringCopy2     
strong ivar layout:     
0x12     
1个非strong，然后2个连续strong     



```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, assign) char charAssign;
@end
@interface SubMemoryAlignObj : MemoryAlignObj
@property (nonatomic, assign) short SubShortAssign;
@property (nonatomic, copy) NSString *SubObjStringCopy1;
@property (nonatomic, strong) NSString *SubObjStringStrong1;
@end
```

MemoryAlignObj InstanceSize:32     
SubMemoryAlignObj InstanceSize:56     
MemoryAlignObj ivarName list:     
_charAssign     
_intAssign     
_stringCopy1     
_stringCopy2     
MemoryAlignObj strong ivar layout:     
0x12     

SubMemoryAlignObj ivarName list:     
_SubShortAssign     
_SubObjStringCopy1     
_SubObjStringStrong1     
SubMemoryAlignObj strong ivar layout:     
0x12     







```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, weak) NSString *stringWeak1;
@property (nonatomic, weak) NSString *stringWeak2;
@property (nonatomic, assign) char charAssign;
@end
@interface SubMemoryAlignObj : MemoryAlignObj
@property (nonatomic, copy) NSString *SubObjStringCopy1;
@property (nonatomic, weak) NSString *SubObjStringWeak1;
@property (nonatomic, strong) NSString *SubObjStringStrong1;
@property (nonatomic, weak) NSString *SubObjStringWeak2;
@property (nonatomic, assign) short SubShortAssign;
@end
```

MemoryAlignObj ivarName list:     
_charAssign           
_intAssign          
_stringCopy1          
_stringCopy2     
_stringWeak1     
_stringWeak2     
MemoryAlignObj strong ivar layout:     
0x12     
MemoryAlignObj weak ivar layout:     
0x32     

SubMemoryAlignObj ivarName list:     
_SubShortAssign     
_SubObjStringCopy1     
_SubObjStringWeak1     
_SubObjStringStrong1     
_SubObjStringWeak2     
SubMemoryAlignObj strong ivar layout:     
0x11     
0x11     
SubMemoryAlignObj weak ivar layout:     
0x21     
0x11     
