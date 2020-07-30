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
SubMemoryAlignObj InstanceSize:88      
MemoryAlignObj ivarName list:      
name: _charAssign, offset: 8, type: c      
name: _intAssign, offset: 12, type: i      
name: _stringCopy1, offset: 16, type: @"NSString"      
name: _stringCopy2, offset: 24, type: @"NSString"      
name: _stringWeak1, offset: 32, type: @"NSString"      
name: _stringWeak2, offset: 40, type: @"NSString"      
SubMemoryAlignObj ivarName list:      
name: _SubShortAssign, offset: 48, type: s      
name: _SubObjStringCopy1, offset: 56, type: @"NSString"      
name: _SubObjStringWeak1, offset: 64, type: @"NSString"      
name: _SubObjStringStrong1, offset: 72, type: @"NSString"      
name: _SubObjStringWeak2, offset: 80, type: @"NSString"      







```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@property (nonatomic, copy) NSString *stringCopy2;
@property (nonatomic, weak) NSString *stringWeak1;
@property (nonatomic, assign) short shortAssign;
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
SubMemoryAlignObj InstanceSize:88      
MemoryAlignObj ivarName list:      
name: _charAssign, offset: 8, type: c      
name: _shortAssign, offset: 10, type: s      
name: _intAssign, offset: 12, type: i      
name: _stringCopy1, offset: 16, type: @"NSString"      
name: _stringCopy2, offset: 24, type: @"NSString"      
name: _stringWeak1, offset: 32, type: @"NSString"      
name: _stringWeak2, offset: 40, type: @"NSString"      
SubMemoryAlignObj ivarName list:      
name: _SubShortAssign, offset: 48, type: s      
name: _SubObjStringCopy1, offset: 56, type: @"NSString"      
name: _SubObjStringWeak1, offset: 64, type: @"NSString"      
name: _SubObjStringStrong1, offset: 72, type: @"NSString"      
name: _SubObjStringWeak2, offset: 80, type: @"NSString"      



```c
@interface MemoryAlignObj : NSObject
@property (nonatomic, copy) NSString *stringCopy1;
@property (nonatomic, assign) int intAssign;
@end
@interface SubMemoryAlignObj : MemoryAlignObj
@property (nonatomic, copy) NSString *SubObjStringCopy1;
@property (nonatomic, weak) NSString *SubObjStringWeak1;
@property (nonatomic, strong) NSString *SubObjStringStrong1;
@property (nonatomic, weak) NSString *SubObjStringWeak2;
@property (nonatomic, assign) short SubShortAssign;
@end
```
SubMemoryAlignObj InstanceSize:64      
MemoryAlignObj ivarName list:      
name: _intAssign, offset: 8, type: i      
name: _stringCopy1, offset: 16, type: @"NSString"      
SubMemoryAlignObj ivarName list:      
name: _SubShortAssign, offset: 24, type: s      
name: _SubObjStringCopy1, offset: 32, type: @"NSString"      
name: _SubObjStringWeak1, offset: 40, type: @"NSString"      
name: _SubObjStringStrong1, offset: 48, type: @"NSString"      
name: _SubObjStringWeak2, offset: 56, type: @"NSString"      
