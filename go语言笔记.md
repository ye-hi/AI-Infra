## Go 语言用途

Go 语言被设计成一门应用于搭载 Web 服务器，存储集群或类似用途的巨型中央服务器的系统编程语言。

对于高性能分布式系统领域而言，Go 语言无疑比大多数其它语言有着更高的开发效率。它提供了海量并行的支持，这对于游戏服务端的开发而言是再好不过了

## Go 语言特色

- 简洁、快速、安全
- 并行、有趣、开源
- 内存管理、数组安全、编译迅速


## 编译&执行
1. go run hello.go --编译+执行
2. go build hello.go--编译，执行：./可执行文件
3. `-o` 参数用于指定输出文件的名称和位置：
	a. go build -o myapp hello.go
	b. go build -o bin/app main.go  # 输出到bin目录下，名称为app

package
**Package（包）** 是 Go 语言中**代码组织的基本单元**，类似于其他语言中的"模块"或"库"。
## 2. Package 的核心特点

### （1）**代码组织**

- 一个包对应一个目录
    
- 一个目录下**所有文件**必须属于**同一个包**
    
- 包名与目录名**不一定**要相同，但**强烈建议相同**
- 
mymath/           # 目录名
├── add.go        # package mymath
└── subtract.go   # package mymath  ← 必须相同！

### （2）**封装性**

- 使用**首字母大小写**控制访问权限：
    
    - **大写开头**：公开（Public） - 可从包外部访问
        
    - **小写开头**：私有（Private）- 仅包内可访问



# Go 语言切片(Slice)

Go 语言切片是对数组的抽象。

Go 数组的长度不可改变，在特定场景中这样的集合就不太适用，Go 中提供了一种灵活，功能强悍的内置类型切片("动态数组")，与数组相比切片的长度是不固定的，可以追加元素，在追加时可能使切片的容量增大。
## 定义切片

你可以声明一个未指定大小的数组来定义切片：

```
var identifier []type
```
切片不需要说明长度。
或使用 **make()** 函数来创建切片:

```
var slice1 []type = make([]type, len)

也可以简写为

slice1 := make([]type, len)
```
也可以指定容量，其中 **capacity** 为可选参数。

```
make([]T, length, capacity)
```

### 切片初始化

```
s :=[] int {1,2,3 }
```
直接初始化切片，[] 表示是切片类型，**{1,2,3}** 初始化值依次是 1,2,3，其 **cap=len=3**。
```
s := arr[:]
```
初始化切片 **s**，是数组 arr 的引用。
```
s := arr[startIndex:endIndex]
```
将 arr 中从下标 startIndex 到 endIndex-1 下的元素创建为一个新的切片。

```
s := arr[startIndex:] 
```

默认 endIndex 时将表示一直到arr的最后一个元素。

```
s := arr[:endIndex] 
```

默认 startIndex 时将表示从 arr 的第一个元素开始。

```
s1 := s[startIndex:endIndex] 
```

通过切片 s 初始化切片 s1。

```
s :=make([]int,len,cap) 
```

通过内置函数 **make()** 初始化切片**s**，**[]int** 标识为其元素类型为 int 的切片。

Map 是引用类型，如果将一个 Map 传递给一个函数或赋值给另一个变量，它们都指向同一个底层数据结构，因此对 Map 的修改会影响到所有引用它的变量——==不能直接赋值==

### 定义 Map

可以使用内建函数 make 或使用 map 关键字来定义 Map:

使用 make 函数
```
map_variable := make(map[KeyType]ValueType, initialCapacity)
```
其中 KeyType 是键的类型，ValueType 是值的类型，initialCapacity 是可选的参数，用于指定 Map 的初始容量。Map 的容量是指 Map 中可以保存的键值对的数量，当 Map 中的键值对数量达到容量时，==Map 会自动扩容==。如果不指定 initialCapacity，Go 语言会根据实际情况选择一个合适的值。
```
// 创建一个空的 Map
m := make(map[string]int)

// 创建一个初始容量为 10 的 Map
m := make(map[string]int, 10)
```

也可以使用字面量创建 Map：

`// 使用字面量创建 Map`
`m := map[string]int{`
    `"apple": 1,`
    `"banana": 2,`
    `"orange": 3,`
`}`


例子：
```
package main

import "fmt"

func main() {
    var siteMap map[string]string /*创建集合 */
    siteMap = make(map[string]string)

    /* map 插入 key - value 对,各个国家对应的首都 */
    siteMap [ "Google" ] = "谷歌"
    siteMap [ "Runoob" ] = "菜鸟教程"
    siteMap [ "Baidu" ] = "百度"
    siteMap [ "Wiki" ] = "维基百科"

    /*使用键输出地图值 */ 
    for site := range siteMap {
        fmt.Println(site, "首都是", siteMap [site])
    }

    /*查看元素在集合中是否存在 */
    name, ok := siteMap [ "Facebook" ] /*如果确定是真实的,则存在,否则不存在 */
    /*fmt.Println(capital) */
    /*fmt.Println(ok) */
    if (ok) {
        fmt.Println("Facebook 的 站点是", name)
    } else {
        fmt.Println("Facebook 站点不存在")
    }
}
```



