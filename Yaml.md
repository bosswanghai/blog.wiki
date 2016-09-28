
YAML 是专门用来写配置文件的语言，非常简洁和强大，远比 JSON 格式方便。

`语法规则`

* 大小写敏感
* 使用缩进表示层级关系
* 缩进时不允许使用Tab键，只允许使用空格。
* 缩进的空格数目不重要，只要相同层级的元素左侧对齐即可

`#` 表示注释

`三种数据结构`

* 对象：键值对的集合，又称为映射（mapping）/ 哈希（hashes） / 字典（dictionary）

对象的一组键值对，使用冒号结构表示。

```
animal: pets
hash: { name: Steve, foo: bar } 
```

* 数组：一组按次序排列的值，又称为序列（sequence） / 列表（list）

一组连词线开头的行，构成一个`数组`

```
- Cat
- Dog
- Goldfish
```

`对象子数组`

```
-
 - Cat
 - Dog
 - Goldfish

```
[ [ 'Cat', 'Dog', 'Goldfish' ] ]

`数组对象`

animal: [Cat, Dog]

`对象数组的混合使用`

```
languages:
 - Ruby
 - Perl
 - Python 
websites:
 YAML: yaml.org 
 Ruby: ruby-lang.org 
 Python: python.org 
 Perl: use.perl.org
 
aaa:
-
 YAML: yaml.org 
 Ruby: ruby-lang.org 
-
 Python: python.org 
 Perl: use.perl.org

  { languages: [ 'Ruby', 'Perl', 'Python' ],

   websites: 
   { YAML: 'yaml.org',
     Ruby: 'ruby-lang.org',
     Python: 'python.org',
     Perl: 'use.perl.org' } }

   [{YAML: yaml.org, Ruby: ruby-lang.org },{Python: python.org, Perl: use.perl.org}]
```

* 纯量（scalars）：单个的、不可再分的值

字符串
布尔值: `true false`
整数
浮点数
Null: `~`
时间: `ISO8601 iso8601: 2001-12-14t21:59:43.10-05:00 `
日期

`数据类型转换`

```
e: !!str 123
f: !!str true

```

##### 字符串

* 基础

str: 这是一行字符串


* 单引号和双引号都可以使用，双引号不会对特殊字符转义。

s1: '内容\n字符串'

* 单引号之中如果还有单引号，必须连续使用两个单引号转义。

str: 'labor''s day'

* 字符串可以写成多行，从第二行开始，必须有一个单空格缩进。换行符会被转为空格

str: 这是一段
  多行
  字符串

* 多行字符串可以使用|保留换行符，也可以使用>折叠换行

```
this: |
  Foo
  Bar
that: >
  Foo
  Bar
```

##### 引用

锚点&和别名*，可以用来引用。

defaults: &defaults
  adapter:  postgres
  host:     localhost

development:
  database: myapp_development
  <<: *defaults

test:
  database: myapp_test
  <<: *defaults
  
`&用来建立锚点（defaults），<<表示合并到当前数据，*用来引用锚点。`

##### 函数和正则表达式

```
# example.yml
fn: function () { return 1 }
reg: /test/
```

