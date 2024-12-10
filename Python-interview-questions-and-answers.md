# 1. 直接赋值，浅拷贝和深度拷贝
直接赋值：其实就是对象的引用
浅拷贝：拷贝父对象，不会拷贝对象的内部的子对象，新的实例拥有独立的父对象，但是子对象和之前的实例是同一个
深拷贝：完全拷贝了父对象及其子对象，新的实例拥有独立的父对象和子对象

例如：

`#!/usr/bin/python`
`# -*-coding:utf-8 -*-`
 
`import copy`
`a = [1, 2, 3, 4, ['a', 'b']] #原始对象`
 
`b = a                       #赋值，传对象的引用`
`c = copy.copy(a)            #对象拷贝，浅拷贝`
`d = copy.deepcopy(a)        #对象拷贝，深拷贝`
 
`a.append(5)                 #修改对象a`
`a[4].append('c')            #修改对象a中的['a', 'b']数组对象`
 
`print( 'a = ', a )`
`print( 'b = ', b )`
`print( 'c = ', c )`
`print( 'd = ', d )`

运行结果：

('a = ', [1, 2, 3, 4, ['a', 'b', 'c'], 5])
('b = ', [1, 2, 3, 4, ['a', 'b', 'c'], 5])
('c = ', [1, 2, 3, 4, ['a', 'b', 'c']])
('d = ', [1, 2, 3, 4, ['a', 'b']])


# 2. 字符串格式化:%和.format
print("网站名：{name}, 地址 {url}".format(name="菜鸟教程", url="www.runoob.com"))
print'a = {0}, b = {1}, c = {2}'.format(a,b,c)
name='zhang'
print(f'my name is {zhang}')

# 3. *args and **kwargs
用*args和**kwargs只是为了方便并没有强制使用它们.
当你不确定你的函数里将要传递多少参数时你可以用*args.例如,它可以传递任意数量的参数:
>>> def print_everything(*args):
        for count, thing in enumerate(args):
...         print '{0}. {1}'.format(count, thing)
...
>>> print_everything('apple', 'banana', 'cabbage')
0. apple
1. banana
2. cabbage

相似的,**kwargs允许你使用没有事先定义的参数名:
>>> def table_things(**kwargs):
...     for name, value in kwargs.items():
...         print '{0} = {1}'.format(name, value)
...
>>> table_things(apple = 'fruit', cabbage = 'vegetable')
cabbage = vegetable
apple = fruit

你也可以混着用.命名参数首先获得参数值然后所有的其他参数都传递给*args和**kwargs.命名参数在列表的最前端.例如:
def table_things(titlestring, **kwargs)

*args和**kwargs可以同时在函数的定义中,但是*args必须在**kwargs前面.

当调用函数时你也可以用*和**语法.例如:
>>> def print_three_things(a, b, c):
...     print 'a = {0}, b = {1}, c = {2}'.format(a,b,c)
...
>>> mylist = ['aardvark', 'baboon', 'cat']# 
>>> print_three_things(*mylist)

a = aardvark, b = baboon, c = cat

# 4. 单例模式

​ 单例模式是一种常用的软件设计模式。在它的核心结构中只包含一个被称为单例类的特殊类。通过单例模式可以保证系统中一个类只有一个实例而且该实例易于外界访问，从而方便对实例个数的控制并节约系统资源。如果希望在系统中某个类的对象只能存在一个，单例模式是最好的解决方案。

__new__()在__init__()之前被调用，用于生成实例对象。利用这个方法和类的属性的特点可以实现设计模式的单例模式。单例模式是指创建唯一对象，单例模式设计的类只能实例 这个绝对常考啊.绝对要记住1~2个方法,当时面试官是让手写的.

4.1 使用__new__方法
class Singleton(object):
    def __new__(cls, *args, **kw):
        if not hasattr(cls, '_instance'):
            orig = super(Singleton, cls)
            cls._instance = orig.__new__(cls, *args, **kw)
        return cls._instance

class MyClass(Singleton):
    a = 1

4.2 共享属性
创建实例时把所有实例的__dict__指向同一个字典,这样它们具有相同的属性和方法.

class Borg(object):
    _state = {}
    def __new__(cls, *args, **kw):
        ob = super(Borg, cls).__new__(cls, *args, **kw)
        ob.__dict__ = cls._state
        return ob

class MyClass2(Borg):
    a = 1

4.3 装饰器版本
def singleton(cls):
    instances = {}
    def getinstance(*args, **kw):
        if cls not in instances:
            instances[cls] = cls(*args, **kw)
        return instances[cls]
    return getinstance

@singleton
class MyClass:
  ...

4.4 import方法
作为python的模块是天然的单例模式
# mysingleton.py
class My_Singleton(object):
    def foo(self):
        pass

my_singleton = My_Singleton()

# to use
from mysingleton import my_singleton

my_singleton.foo()

# 5. Python中的作用域
本地作用域（Local）→当前作用域被嵌入的本地作用域（Enclosing locals）→全局/模块作用域（Global）→内置作用域（Built-in）

列表基本操作：
list1 = [1,2,3,4]
访问列表中的值：list1[0]
更新列表:list1.append(10)
删除列表元素:del list1[2]

L = ['Google', 'Runoob', 'Taobao']
L[2]:'Taobao'
L[-2]:'Runoob'
L[1:]:['Runoob', 'Taobao']
Python包含以下函数操作list:

cmp(list1, list2)：比较两个列表的元素
[len(list)]：列表元素个数
max(list)：返回列表元素最大值
[min(list)]：返回列表元素最小值
[list(seq)]：将元组转换为列表

Python包含以下方法:
list.append(obj)：在列表末尾添加新的对象
list.count(obj)：统计某个元素在列表中出现的次数
list.extend(seq):在列表末尾一次性追加另一个序列中的多个值（用新列表扩展原来的列表）
list.index(obj):从列表中找出某个值第一个匹配项的索引位置
list.insert(index, obj:将对象插入列表
list.pop([index=-1]): 移除列表中的一个元素（默认最后一个元素），并且返回该元素的值
list.remove(obj):移除列表中某个值的第一个匹配项
list.reverse():反向列表中元素
list.sort(cmp=None, key=None, reverse=False):对原列表进行排序
