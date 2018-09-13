python使用命名空间记录变量。
python中的命名空间就像是一个dict，key是变量的名字，value是变量的值。
python中，每个函数都有一个自己的命名空间，叫做local namespace，它记录了函数的变量。
python中，每个module有一个自己的命名空间，叫做global namespace，它记录了module的变量，包括 functions, classes 和其它imported modules，还有 module级别的 变量和常量。
还有一个build-in 命名空间，可以被任意模块访问，这个build-in命名空间中包含了build-in function 和 exceptions。
当python中的某段代码要访问一个变量x时，python会在所有的命名空间中寻找这个变量，查找的顺序为:
local namespace - 指的是当前函数或者当前类方法。如果在当前函数中找到了变量，停止搜索
global namespace - 指的是当前的模块。如果在当前模块中找到了变量，停止搜索
build-in namespace - 如果在之前两个namespace中都找不到变量x，python会假设x是build-in的函数或者变量。如果x不是内置函数或者变量，python会报错NameError。