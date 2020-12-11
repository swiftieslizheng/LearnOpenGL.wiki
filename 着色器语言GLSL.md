### 数据类型
GLSL中的数据类型主要分为标量、向量、矩阵、采样器、结构体、数组、空类型七种类型

- 标量：标量表示的是只有大小没有方向的量，在GLSL中标量只有bool、int和float三种。对于int，和C一样，可以写为十进制（16）、八进制（020）或者十六进制（0x10）。对于标量的运算，我们最需要注意的是精度，防止溢出问题。
- 向量：向量我们可以看做是数组，在GLSL通常用于储存颜色、坐标等数据，针对维数，可分为二维、三维和四位向量。针对存储的标量类型，可以分为bool、int和float。共有vec2、vec3、vec4，ivec2、ivec3、ivec4、bvec2、bvec3和bvec4九种类型，数组代表维数、i表示int类型、b表示bool类型。需要注意的是，GLSL中的向量表示竖向量，所以与矩阵相乘进行变换时，矩阵在前，向量在后（与DirectX正好相反）。向量在GPU中由硬件支持运算，比CPU快的多。
> 1. 作为颜色向量时，用rgba表示分量，就如同取数组的中具体数据的索引值。三维颜色向量就用rgb表示分量。比如对于颜色向量vec4 color，color[0]和color.r都表示color向量的第一个值，也就是红色的分量。其他相同。<br>
> 2. 作为位置向量时，用xyzw表示分量，xyz分别表示xyz坐标，w表示向量的模。三维坐标向量为xyz表示分量，二维向量为xy表示分量。<br>
> 3. 作为纹理向量时，用stpq表示分量，三维用stp表示分量，二维用st表示分量。<br>
- 矩阵：在GLSL中矩阵拥有2*2、3*3、4*4三种类型的矩阵，分别用mat2、mat3、mat4表示。我们可以把矩阵看做是一个二维数组，也可以用二维数组下表的方式取里面具体位置的值。
- 采样器：采样器是专门用来对纹理进行采样工作的，在GLSL中一般来说，一个采样器变量表示一副或者一套纹理贴图。所谓的纹理贴图可以理解为我们看到的物体上的皮肤。
- 结构体：和C语言中的结构体相同，用struct来定义结构体，关于结构体参考C语言中的结构体。
- 数组：数组知识也和C中相同，不同的是数组声明时可以不指定大小，但是建议在不必要的情况下，还是指定大小的好。
- 空类型：空类型用void表示，仅用来声明不返回任何值得函数。
### 运算符
1. 索引：[]
2. 前缀自加和自减：++，–
3. 一元非和逻辑非：~，！
4. 加法和减法：+，-
5. 等于和不等于：==，！=
6. 逻辑异或：^^
7. 三元运算符号，选择：？:
8. 成员选择与混合：.
9. 后缀自加和自减：++，–
10. 乘法和除法：*，/
11. 关系运算符：>，<，=，>=，<=，<>
12. 逻辑与：&&
13. 逻辑或：||
14. 赋值预算：=，+=，-=，*=，/=
### 类型转换
GLSL的类型转换与C不同。在GLSL中类型不可以自动提升<br>
比如float a=1;就是一种错误的写法，必须严格的写成float a=1.0，也不可以强制转换，即float a=(float)1;也是错误的写法，但是可以用***内置函数***来进行转换，如float a=float(1);还有float a=float(true);（true为1.0，false为0.0）等，值得注意的是，***低精度的int不能转换为低精度的float***。
### 流程控制
- if(){}、if(){}else{}、if(){}else if(){}else{}
- while(){}和do{}while()
- for(;;){}
- break和continue
### 函数
- in：输入参数，无修饰符时默认为此修饰符。
- out：输出参数。
- inout：既可以作为输入参数，又可以作为输出参数。
### 浮点精度
与顶点着色器不同的是，在***片元着色器***中使用浮点型时，必须指定浮点类型的精度，否则编译会报错。精度有三种，分别为：
- lowp：低精度。8位。
- mediump：中精度。10位。
- highp：高精度。16位。
### 内建变量
在着色器中我们一般都会声明变量来在程序中使用，但是着色器中还有一些特殊的变量，不声明也可以使用，这些变量叫做内建变量。內建变量，相当于着色器硬件的输入和输出点，使用者利用这些输入点输入之后，就会看到屏幕上的输出。通过输出点可以知道输出的某些数据内容。
#### 顶点着色器的内建变量
输入变量：<br>
gl_Position：顶点坐标<br>
gl_PointSize：点的大小，没有赋值则为默认值1，通常设置绘图为点绘制才有意义。<br>
#### 片元着色器的内建变量
输入变量<br>
gl_FragCoord：当前片元相对窗口位置所处的坐标。<br>
gl_FragFacing：bool型，表示是否为属于光栅化生成此片元的对应图元的正面。<br>
输出变量<br>
gl_FragColor：当前片元颜色<br>
gl_FragData：vec4类型的数组。向其写入的信息，供渲染管线的后继过程使用。<br>

## 指定顶点属性
### 常量顶点属性

```
void glVertexAttrib1f ( GLuint indx, GLfloat x )
void glVertexAttrib1fv ( GLuint indx, const GLfloat *values )
void glVertexAttrib1fv ( GLuint indx, const GLfloat *values )
void glVertexAttrib2f ( GLuint indx, GLfloat x, GLfloat y )
void glVertexAttrib2fv ( GLuint indx, const GLfloat *values )
void glVertexAttrib3f ( GLuint indx, GLfloat x, GLfloat y, GLfloat z )
void glVertexAttrib3fv ( GLuint indx, const GLfloat *values )
void glVertexAttrib4f ( GLuint indx, GLfloat x, GLfloat y, GLfloat z, GLfloat w )
void glVertexAttrib4fv ( GLuint indx, const GLfloat *values )
```
### 顶点数组
```
void glVertexAttribPointer ( GLuint indx, GLint size, GLenum type, GLboolean normalized, GLsizei stride, const GLvoid *ptr )
```
