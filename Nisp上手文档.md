# Nisp


## 什么是Nisp ？

`Nisp`是一种思想，一切皆函数`()`。基本语法规则为`(? )`，其中的`?`是定义在`Sandbox(沙盒)`里的方法，可通过`( help )`列举所有沙盒方法。

```js
["$", "*", "+", "-", "/", ":", "apply", "def", "do", "file", "fn", "get", "glob", "help", "id", "jsonp", "log", "map", "merge", "num", "page", "parse", "pick", "query", "reduce", "set", "str", "stringify", "template", "throw", "|"]
```

## 目的

设计`Nisp`的目的在于灵活地定义不同的方法规则来满足不同的需求，而方法去解析用户输入的参数时，依然使用`(? )`的解析形式。


## 快速上手

一切以`(? )`为基础，`?`内可以填入不同的方法。

例如想生成一段`JSON`数据`{ "key1":"value1" }`，`?`应该填入`:`代表`JSON`数据，那么表达式为`(: key1 value1)`。

再比如想生成数组`[1,2,3]`，`?`应该填入`|`代表数组数组，表达式为`(| 1 2 3)`。

更多的`?`函数用法，见下面的方法解析


## 常用方法解析

### $

基本语法：`($ arg1)`

将原始输入值转成规范的基本数据类型(Number/Boolean/String)，调用其它方法时，同时也会在外包一层`$`，转成基本数据类型。

```json
(:
    value (:
       number 1234
       string ($
            str1
       )
       boolean ($
            true
       )
    )
)

=> 

{
    value: {
        number: 1234,
        string: 'str1',
        boolean: true
    }
}
```

### +-*/

基本语法：`(+ arg1 arg2 ...)`、`(- arg1 arg2)`、`(* arg1 arg2 ...)`、`(/ arg1 arg2)`

> 当`(/ 1 0)`时，会返回null

当

```json
(:
    value (:
        add (+
             1 1
        )
        sub (-
            2 1
        )
        multipy (*
            2 2
        )
        divide (/
            10 5
        )
    )   
)


=>

{
    value: {
        add: 2,
        sub: 1,
        multipy: 4,
        divide: 2
    }
}
```


### :

基本语法：`(: key value)`

实现原理：('list',k1,v1,k2,v2)`dict`-> 用`obj[k] = v`

生成JSON，

```json
(:
    value(:
        a 1
        b 2
    )
)

=> 

{
    a: 1,
    b: 2
}

```


### |
生成数组

实现原理：["list",a,b,c,d]  直接用`arr.push(args[i])`

```json
(:
    value(|
        a b c d
    )
)

=> 

{
    value: [
        'a',
        'b',
        'c',
        'd'
    ]
}
```

### str
基本用法：`(str arg)`，将`arg`的值转成字符串。
```json
(:
    value(str
        (|
            true 12345
        )
    )
)

=>
{
    value: 'true,12345'
}
```

### num

基础用法：`(num arg)`，将`arg`转成数字类型，`true`为`1`，`false`为`2`

```json
(:
    value(:
        a (num 123)
        b (num '2121')
        c (num 'weofjewio')
        d (num true)
        f (num false)
    )    
)

=>

{
    value: {
        a: 123,
        b: 2121,
        c: null,
        d: 1,
        f: 0
    }
}
```

### get
用来获取指定`key`值

基本用法`(get data arg2)`，`(arg1)`为传入的原始值， `arg2`填入`key`。最终得到`key`对应的`value`值

例：获取JSON中的`data2`中的`data2-1`值。

```json
(:
    value(get (:
            version '1.0'
            status '200'
            value (:
                key1 value1
            )
            data (|
                (:
                    data1 data1            
                )
                (:
                    data2 (:
                      data2-1 data2-1  
                      data2-2 data2-2
                    )
                )
            )        
        ) data[1].data2.data2-1
    )
)

=>

{
    value: 'data2-1'
}
```

### set
基本用法：`(set data)`，添加数据`data`
```json
(:
    value(set
        abc 
    )  
)

=>

{
    value: 'abc'
}
```




### jsonp

作用：用来完成Ajax的`jsonp`跨域请求
基本用法：`(jsonp callbackName data)`，`callbackName`为回调函数名，`data`为json数据。

```json
(:
    value(jsonp
      callback (:
            status 200
      )
    )
)

=>

{
    value: 'callback({"status":200})'
}
```

###apply
基本用法：`(apply ? data)`，类似于`JS`中的`apply`，`?`中为`help`提供的方法 ，用于改变调用主体对象，将`data`值传给`?`中的方法去使用。
```json
(:
    value(:
        key (apply
            | (| 1  2) 
        )
        key2 (apply
            : (| key2-1 value2)
        )
    )    
)

=>
{
    value: {
        key: [
            1,
            2
        ],
        key2: {
            key2-1: 'value2'
        }
    }
}

```

### stringify
基本用法：`(stringify val)`，将值传成JSON字符串。

```json
(:
    value(stringify
      (:
            key value            
      )
    )    
)

=> 

{
    value: '{"key":"value"}'
}
```

### help
基本用法：`( help )`
帮助函数，查看提供的方法。类似于`--help`作用

```json
(:
    value( help )
)

=>

{value: ['$', '*', '+', '-', '/', ':', 'apply', 'def', 'do', 'file', 'fn', 'get', 'glob', 'help', 'id', 'jsonp', 'log', 'map', 'merge', 'num', 'page', 'parse', 'pick', 'query', 'reduce', 'set', 'str', 'stringify', 'template', 'throw', '|'] }

```

### def
基本用法：`(def sandboxName val)`，用户可以添加沙盒里没有提供的方法以满足业务需求。

```json

```

### do
基本用法：`(do val1 val2 val3 ...)`，用于获取`()`内的最后一个值。
```json
(:
    value(do
        1 2 3 4
    )
)

=>

{
    value: 4
}

```

### throw
基本用法：`(throw errorName)`，抛出错误。
```json
(:
    
    value(: 
        key1 1
        key2 (throw
            error 
        ) 
    )
)

=>

nisp error: "error"
stack: [
    "throw",
    4,
    ":",
    2,
    ":",
    0
]
```


### file
### fn
### glob
### id
### log
### map
### merge
### page
### parse
### pick
### query
### reduce
### template



## 思想

`Nisp`采用分治思想，将一个大的问题分解成有相似解决方案的小问题，分而治之。例如`(+ (+ 1 1) 1)`表达式，`(? )`中的`?`为`+`，将会使用沙盒定义的`+`方法，做加法操作，被分解成`(+ 1 1)`=> `2`，`(+ 2 1)`=>`3`。用户只需输入`exp`表达式，使用到`sandbox`里的方法，经过`nisp`，将最终输出用户所需的值。


