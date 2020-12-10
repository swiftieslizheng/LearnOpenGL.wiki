### 创建和链接程序
- 使用 native int glCreateProgram() 创建一个空的程序对象<br>
- 使用 native void glDeleteProgram(int program) 删除一个程序对象<br>
- 使用 native void glAttachShader(int program,int shader) 链接着色器和程序<br>
- 使用 native void glDetachShader(int program,int shader) 断开着色器和程序<br>
- 使用 native void glLinkProgram(int program) 链接生成最终的硬件指令<br>
- 使用 native void glGetProgramiv(int program,int pname,int[] params,int offset)/glGetProgramiv(int program,int pname,java.nio.IntBuffer params) 检测链接状态

pname 获取信息的参数：

```java
    public static final int GL_LINK_STATUS                               = 0x8B82;
    public static final int GL_VALIDATE_STATUS                           = 0x8B83;
    public static final int GL_ATTACHED_SHADERS                          = 0x8B85;
    public static final int GL_ACTIVE_UNIFORMS                           = 0x8B86;
    public static final int GL_ACTIVE_UNIFORM_MAX_LENGTH                 = 0x8B87;
    public static final int GL_ACTIVE_ATTRIBUTES                         = 0x8B89;
    public static final int GL_ACTIVE_ATTRIBUTE_MAX_LENGTH               = 0x8B8A;
```
- 使用 native void glUseProgram(int program) 设置指定程序为活动程序<br>

