## assign
　　不参与内存管理（不更改引用计数），用来修饰基本数据类型（int，BOOL，NSIntenger等），用来修饰对象会造成野指针，赋值开辟空间结束后会被释放，指针仍存在，造成野指针。</small>
<small>　　OC基本数据类型：```short``` ```int``` ```char``` ```long``` ```unsigned int``` ```unsigned short``` ```unsigned long``` ```long long``` ```NSIntenger``` ```NSUINtenger``` ```float``` ```double```
## copy
<small>　　新开辟一块内存空间，引用计数+1（深拷贝），copy常用来修饰NSString，NSArray，NSDictionay，NSData因为他们有对应的可变类型，防止无意间改变改变对象。copy跟strong、retain互斥。一般不要把copy用来修饰NSMutablexxx等可变类型（如下例子）</small>
```
@interface ViewController ()
@property (nonatomic, copy) NSMutableArray *mutableArray_copy;
@end

@implementation ViewController
 - (void)viewDidLoad {

    [super viewDidLoad];
    NSMutableArray *mutableArray = [NSMutableArray arrayWithObject:@"你好吗？"];
    self.mutableArray_copy = mutableArray;
    [self.mutableArray_copy addObject:@"你好"];
}
```
<small>　　会报错，因为执行 ```self.mutableArray_copy = mutableArray;``` 时候会调用mutableArray_copy的copy方法，默认copy方法类似 ```_mutableArray_copy = [mutableArray_copy copy];``` 结果变成NSArray，执行addObject方法是会报错。</small>
　　<small>●当用可变类型来给不可变类型赋值时，copy修饰的属性会新开辟空间引用计数+1，用不可变类型赋值时，不会开辟新空间，直接引用计数+1（如下例）</small>
```
@interface viewCOntroller ()

@property (nonatomic, strong) NSString *strongString;
@property (nonatomic, copy) NSString *copyedString;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    [self test];
}

- (void)test {
    NSString *string = [NSString stringWithFormat:@"abc"];
    
    self.strongString = string;
    self.copyedString = string;
    
    NSLog(@"origin string : %p", string);
    NSLog(@"strong string : %p", _strongString);
    NSLog(@"copyed string : %p", _copyedString);
}

@end
```
<small>输出结果：

origin string : 0xa000000006362613

strong string : 0xa000000006362613

copyed string : 0xa000000006362613
</small>

```
@interface viewCOntroller ()

@property (nonatomic, strong) NSString *strongString;
@property (nonatomic, copy) NSString *copyedString;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    [self test];
}

- (void)test {
  NSMutableString *string = [NSMutableString stringWithFormat:@"abc"];
  self.strongString = string;
  self.copyedString = string;
  NSLog(@"origin string : %p", string);
  NSLog(@"strong string : %p", _strongString);
  NSLog(@"copyed string : %p", _copyedString);
  
  [string appendString:@"22222"];
  NSLog(@"origin string: %p , %@", string, string);
  NSLog(@"strong string: %p , %@", _strongString, _strongString);
  NSLog(@"copy string  : %p , %@", _copyedString, _copyedString);
}
```
<small>输出结果：

origin string : 0x618000262580

strong string : 0x618000262580

copyed string : 0xa000000006362613

origin string: 0x618000262580 , abc22222

strong string: 0x618000262580 , abc22222

copy string  : 0xa000000006362613 , abc
</small>
#### strong
<small>　　强引用，使用引用计数，对象销毁后指针不会被置为空。</small>
#### weak
<small>　　弱引用，不使用引用计数，可以防止引用循环，delegate一般也用weak修饰
　　· weak和assign区别：对象销毁后后，weak修饰的指针会置为空。
</small>
#### nonatomic
<small>　　非原子，不会生成线程安全代码，属性可以同时被多个线程访问，访问速度快。</small>
#### atomic
<small>　　保证原子性，只有一个线程可以访问属性，线程安全（不能保证绝对的线程安全），但是访问速度慢。</small>
#### retain
<small>　　与strong对应，使用引用计数，计数为0会释放对象。</small>
#### readonly
<small>　　不会自动生成setter方法，的手动写set方法才可以赋值。</small>
#### readwrite
<small>　　会自动生成setter、getter方法，属性默认都是readwrite。</small>