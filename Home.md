
 ###   jsp标准标签库（JSTL）是一个jsp的标签集合，他封装了jsp应用的核心功能；
***
*   Core 标签库、url:http://java.sun.com/jsp/jstl/core 、 前缀：'c';

*   XML processing 标签库、url:http://java.sun.com/jsp/jstl/xml 、 前缀：'x';

*   I18N formatting 标签库、 url:http://java.sun.com/jsp/jstl/fmt 、前缀：'fmt';

*   Database access 标签库、 url:http://java.sun.com/jsp/jstl/sql 、前缀：'sql';

*   Functions 标签库、url:http://java.sun.com/jsp/jstl/functions 、前缀：'fn';

***
### core 标签库被称为核心标签库，该标签库中共有14个标签，分为4类
*         多用途核心标签： <c:out> 、 <c:set> 、 <c:remove> 、 <c:catch> 。

*         条件控制标签： <c:if> 、 <c:choose> 、 <c:when> 、 <c:otherwise> 。

*         循环控制标签： <c:forEach> 、 <c:forTokens> 。

*         URL 相关标签： <c:import> 、 <c:url> 、 <c:redirect> 、 <c:param> 。


***

### 1<c:out>标签

属性：value
	功能：输出到页面的数据，可以是 EL 表达式或常量（必须）

属性：default
	功能：当 value 为 null 时显示的数据（可选）


### <c:set>标签

value
	值的信息，可以是 EL 表达式或常量

target
	被赋值的 JavaBean 实例的名称，若存在该属性则必须存在 property 属性（可选）

property
	JavaBean 实例的变量属性名称（可选）

var
	被赋值的变量名（可选）

scope
变量的作用范围，若没有指定，默认为 page （可选）


### <c:remove>标签

var
	需要被删除的变量名

scope
	变量的作用范围，若没有指定，默认为全部查找（可选）



### <:if>标签

test
	需要判断的条件

var
	保存判断结果 true 或 false 的变量名，该变量可供之后的工作使用（可选）

scope
	变量的作用范围，若没有指定，默认为保存于 page 范围中的变量（可选）

### <c:forEach>标签

items
	进行循环的集合（可选）

begin
	开始条件（可选）

end
	结束条件（可选）

step
	循环的步长，默认为 1 （可选）

var
	做循环的对象变量名，若存在 items 属性，则表示循环集合中对象的变量名（可选）

varStatus
	显示循环状态的变量（可选）




### <c:forTokens>标签

items
	进行分隔的 EL 表达式或常量

delims
	分隔符

begin
	开始条件（可选）

end
	结束条件（可选）

step
	循环的步长，默认为 1 （可选）

var
	做循环的对象变量名（可选）

varStatus
	显示循环状态的变量（可选）




###  <c:import> 标签

url
	需要导入页面的 URL

context
	   Web Context 该属性用于在不同的 Context 下导入页面，当出现 context 属性时，必须以“ / ”开头，此时也需要 url 属性以“ / ”开头（可选）

charEncoding
	导入页面的字符集（可选）

var
	可以定义导入文本的变量名（可选）

scope
	导入文本的变量名作用范围（可选）

varReader
	接受文本的 java.io.Reader 类变量名（可选）






### <c:url> 标签

value
	页面的 URL 地址

context
	    Web Context 该属性用于得到不同 Context 下的 URL 地址，当出现 context 属性时，必须以“ / ”开头，此时也需要 url 属性以“ / ”开头（可选）

charEncoding
	URL 的字符集（可选）

var
	存储 URL 的变量名（可选）



###  用于页面重定向的 <c:redirect> 标签

<c:redirect> 用于页面的重定向，该标签的作用相当于 response.setRedirect 方法的工作。它包含 url 和 context 两个属性，属性含义和 <C:url> 标签相同。



### <c:param> 标签

name
	传递的参数名

value
	传递的参数值（可选）

scope
	变量名作用范围（可选）