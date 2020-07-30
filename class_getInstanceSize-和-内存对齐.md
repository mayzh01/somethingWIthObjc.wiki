```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, assign) char charAssign;
@end
```
InstanceSize:32   
ivarName list:   
_charAssign   
_intAssign   
_stringCopy1    
_stringCopy2   

```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, assign) char charAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@end
```
InstanceSize:32   
ivarName list:   
_charAssign   
_intAssign   
_stringCopy1   
_stringCopy2   

```c
@interface MemoryAlignObj : NSObject
{
    NSString *stringCopy1;
    int intAssign;;
}
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, assign) char charAssign;
@end
```
InstanceSize:32   
ivarName list:   
stringCopy1   
intAssign   
_charAssign   
_stringCopy2   
Property中的变量会自动优化，基础类型，char、short、int会前移   

```c
@interface MemoryAlignObj : NSObject
{
    int intAssign;;
    NSString *stringCopy1;
}
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, assign) char charAssign;
@end
```
Ivar和property中的ivar会合并优化   
InstanceSize:40   
ivarName list:   
intAssign   
stringCopy1   
_charAssign   
_stringCopy2   
大括号里的ivar不会变化位置   

```c
@interface MemoryAlignObj : NSObject
{
    int intAssign;;
    NSString *stringCopy1;
    NSString *stringCopy2;
    char charAssign;
}
@end
```
InstanceSize:40   
ivarName list:   
intAssign   
stringCopy1   
stringCopy2   
charAssign   


```c
@interface MemoryAlignObj : NSObject
{
    int intAssign;;
    char charAssign;
    NSString *stringCopy1;
    NSString *stringCopy2;
}
@end
```
InstanceSize:32   
ivarName list:   
intAssign   
charAssign   
stringCopy1   
stringCopy2   

```c
@interface MemoryAlignObj : NSObject
{
    NSString *stringCopy1;
    int intAssign;;
    NSString *stringCopy2;
    char charAssign;
}
@end
```
InstanceSize:40   
ivarName list:   
stringCopy1   
intAssign   
stringCopy2   
charAssign   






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
SubMemoryAlignObj InstanceSize:56   
MemoryAlignObj ivarName list:   
_charAssign   
_intAssign   
_stringCopy1   
_stringCopy2   
SubMemoryAlignObj ivarName list:   
_shortAssign   
_SubObjStringCopy1   
_SubObjStringStrong1   

```c
@interface MemoryAlignObj : NSObject
@end
@interface SubMemoryAlignObj : MemoryAlignObj
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, assign) char charAssign;
@property (nonatomic, assign) short SubShortAssign;
@property (nonatomic, copy) NSString *SubObjStringCopy1;
@property (nonatomic, strong) NSString *SubObjStringStrong1;
@end
```
intAssign、charAssign、shortAssign占用的字节分别4、1、2，对齐为8   
SubMemoryAlignObj InstanceSize:48   
SubMemoryAlignObj ivarName list:   
_charAssign   
_SubShortAssign   
_intAssign   
_stringCopy1   
_stringCopy2   
_SubObjStringCopy1   
_SubObjStringStrong1   