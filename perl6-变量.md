
###标量
```perl
my $name = 'John Doe';
say $name.uc;     #转大写 JOHN DOE
say $name.chars;  #统计字符个数 8
say $name.flip;   #反转  eoD nhoJ
```


###数组
```perl
my @animal=['a','b','c'];
say @animal.elems # 统计元素个数
@animal.push('d')  # 追加元素到数组
@animal.pop()   #移除最后一个元素
@animal.splice(1,2) #从index 1 开始移出2个元素
```

###perl6中也可以在声明中强制数组的长度
```perl
my @aa[3];       #只能存放3个元素
```
###多维数组
```perl
my @tbl[3;2];
@tbl[0;0] = 1;
@tbl[0;1] = "x";
@tbl[1;0] = 2;
@tbl[1;1] = "y";
@tbl[2;0] = 3;
@tbl[2;1] = "z";
say @tbl
```

###哈希HASH
```perl
#直接赋值
my %capitals = ('UK','London','Germany','Berlin'); 
my %capitals = (UK => 'London', Germany => 'Berlin'); 

#添加键值对
%capitals.push: (France => 'Paris');
say %capitals.kv; # 获得所有的键值对
say %capitals.keys; #获得所有的键
say %capitals.values; #获得所有的值
```

###变量类型TYPE
```perl
#变量的类型有
#Str字符串类型
#Int 整数类型
#RAT 小数类型
#BOOL 逻辑类型
#COOL (INT+STRING+RAT)
#Any 任意类型
#声明格式：my TYPE varriable;
my Int $var;
```

###绑定:=
**REPL 不支持绑定操作符**
----1.pl6----
```perl
my $a;
my $b;
$b := $a; #a和b 绑在了一根绳子上
$a=8;
say $a,$b; #  8 8
$b=9;
say $a,$b; # 9 9
```

> perl6 1.pl6

