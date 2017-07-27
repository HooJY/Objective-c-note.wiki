### @property关键字
### assign
<small>　　不参与内存管理（不更改引用计数），用来修饰基本数据类型（int，BOOL，NSIntenger等），用来修饰对象会造成野指针，赋值开辟空间结束后会被释放，指针仍存在，造成野指针。</small>
<small>　　OC基本数据类型：```short``` ```int``` ```char``` ```long``` ```unsigned int``` ```unsigned short``` ```unsigned long``` ```long long``` ```NSIntenger``` ```NSUINtenger``` ```float``` ```double```</small>
#### copy
<small>　　新开辟一块内存空间，引用计数+1（深拷贝），copy常用来修饰NSString，NSArray，NSDictionay，NSData因为他们有对应的可变类型，防止无意间改变改变对象。copy跟strong、retain互斥。一般不要把copy用来修饰NSMutablexxx等可变类型（如下例子）</small>
```
@interface ViewController ()
@property (nonatomic, copy) NSMutableArray *mutableArray_copy;
@end

@implementation ViewController
- (void)viewDidLoad {

    [super viewDidLoad];
    NSMutableArray *mutableArray = [NSMutableArray arrayWithObject:@"哈哈"];
    self.mutableArray_copy = mutableArray;
    [self.mutableArray_copy addObject:@"呵呵"];
}
```
<small>　　会报错，因为执行 ```self.mutableArray_copy = mutableArray;``` 时候会调用mutableArray_copy的copy方法，默认copy方法类似 ```_mutableArray_copy = [mutableArray_copy copy];``` 结果变成NSArray，执行addObject方法是会报错。</small>
#### strong
<small>　　</small>
#### weak
<small>　　</small>
#### nonatomic
<small>　　</small>
#### atomic
<small>　　</small>
#### retain
<small>　　</small>
#### readonly
<small>　　</small>
#### readwrite
<small>　　</small>
