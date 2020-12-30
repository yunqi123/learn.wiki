一、	类加载
1. 在Java代码中，类型的加载、连接与初始化过程都是在程序运行期间完成的
二、	Java虚拟机与程序的生命周期
1.	在以下几种情况中，Java虚拟机将结束生命周期
1)	执行了System.exit()
2)	程序正常执行结束
3)	程序在执行过生中遇到了异常或错误而异常终止
4)	由于操作系统出现错误而导致Java虚拟机进程终止
2.	类的加载、连接、初始化、使用、卸载（将类从内存中移除）
1）	加载：查找并加载类的二进制数据
2）	连接：
	验证：确保被加载类的正确性
	准备：为类的静态变量分配内存，并将其初始化为默认值
	解析：把类中的符号引用装换为直接引用
3）	初始化：为类的静态变量赋予正确的初始值
3.	Java对类的使用方式分为两种，所有的Java虚拟机实现必须在每个类或接口被Java程序“首次主动使用”时才初始化他们。
1）	主动使用
2）	被动使用
4.	Java对类的主动使用分为（七种）：
1）	创建类的实例
2）	访问某个类或接口的静态变量，或者对该静态变量赋值 
getstatic 
putstatic
3）	调用类的静态方法
invokstatic
4）	反射（Class.forName(“XXX”)）
5）	初始化一个类的子类
初始化一类，会将其所有父类都初始化
6）	Java虚拟机启动时被标明为启动类的类
7）	JDK1.7 开始提供的动态语言支持：
Java.lang.invoke.MethodHandle实例的解析结果
REF_getstatic
REF_putstatic
REF_invkestatic
5.	除了上述七种情况，其他使用Java类的方式都被看作是对类的被动使用，都不会导致类的初始化
三、	类的加载
1.	类的加载：将类的.class文件中的二进制数据读入内存中，将其放在运行时数据区的方法区（元数据空间）内，然后再内存中创建一个java.lang.Class对象，用来封装类在方法区内的数据结构
2.	加载.class文件的方式
1）	从本地系统中直接加载
2）	通过网络下载
3）	从zip，jar等归档文件中加载
4）	从专有数据库中提取
5）	将Java源文件动态编译为.class文件（1.动态代理有运用到，类在运行期生成，编译时不存在 2.web开发语言中，JSP最终转换成Servlet）
6）	
3.	
`package classloader;

/*
1.对于静态字段来说，只用直接定义了该字段的类才会被初始化
2.当一个类在初始化时要求其父类全部都已经初始化完成
-XX:+TraceClassLoading：用于追踪类的加载信息并打印出来
3.所有的JVM参数都是以-XX: 开头
-XX:+<option> 表示要开启option选项
-XX:-<option> 表示要关闭option选项
-XX:<option>=<value> 将option的值设置为value
 */

public class MyTest1 {
    public static void main(String[] args) {

        /*
        MyParent1 static block
        hello world

        MyChild1没有被初始化，但它有没有被加载呢
        [Loaded classloader.MyParent1 from file:/D:/workspace/jvm/target/classes/]
        [Loaded classloader.MyChild1 from file:/D:/workspace/jvm/target/classes/]
         MyParent1 static block[Loaded java.net.URI from C:\Program Files\Java\jdk1.8.0_112\jre\lib\rt.jar]

         hello world
         */
        System.out.println(MyChild1.str);

        /*
        MyParent1 static block
        MyChild2 static block
        welcome
         */
        System.out.println(MyChild2.str2);
    }
}

class MyParent1 {
    public static String str = "hello world";

    static {
        System.out.println("MyParent1 static block");
    }
}

class MyChild1 extends MyParent1 {
    static {
        System.out.println("MyChild1 static block");
    }
}

class MyChild2 extends MyParent1 {
    public static String str2 = "welcome";
    static {
        System.out.println("MyChild2 static block");
    }
}


`
`package classloader;

/*
1.在编译阶段，常量会被存入调用这个常量的方法所在的类的常量池中。
本质上，使用常量并没有直接引用到定义常量的类，因此不会触发定义常量的类的初始化
2.javap -c .Class文件  反编译
3.助记符：
ldc表示将int，float或是String类型的常量值从常量池中推送至栈顶（表示将要用到）
bipush：表示将单字节（-128~127）的常量值推送至栈顶
sipush：表示将一个短整型（-32768~32767）的常量值推送至栈顶
i_const_1：将int 1推送至栈顶（1~5使用i_const_X助记符）
 */

public class MyTest2 {
    public static void main(String[] args) {
        /*
        MyPenent2 static block
        hello world
         */
        System.out.println(MyPenent2.str);

        /*
        str2

        ldc
        strs被存入MyTest2的常量池中，甚至编译结束后，可以将Myparent2的class文件删除，程序也可以正常执行
         */
        System.out.println(MyPenent2.str2);

        /*
        7

        bipush
         */
        System.out.println(MyPenent2.s);

        /*
        128

        sipush
         */
        System.out.println(MyPenent2.i);

        /*
        1

        i_const_1
         */
        System.out.println(MyPenent2.i);
    }
}

class MyPenent2 {
    public static String str = "hello world";
    public static final String str2 = "str2";
    public static final short s = 7;
    public static final int i = 128;
    public static final int m = 1;

    static {
        System.out.println("MyPenent2 static block");
    }
}
`

/*
1.在编译阶段，常量会被存入调用这个常量的方法所在的类的常量池中。
本质上，使用常量并没有直接引用到定义常量的类，因此不会触发定义常量的类的初始化
2.javap -c .Class文件  反编译
3.助记符：
ldc表示将int，float或是String类型的常量值从常量池中推送至栈顶（表示将要用到）
bipush：表示将单字节（-128~127）的常量值推送至栈顶
sipush：表示将一个短整型（-32768~32767）的常量值推送至栈顶
i_const_1：将int 1推送至栈顶（-1~5使用i_const_X助记符）
 */

public class MyTest2 {
    public static void main(String[] args) {
        /*
        MyPenent2 static block
        hello world
         */
        System.out.println(MyPenent2.str);

        /*
        str2

        ldc
        strs被存入MyTest2的常量池中，甚至编译结束后，可以将Myparent2的class文件删除，程序也可以正常执行
         */
        System.out.println(MyPenent2.str2);

        /*
        7

        bipush
         */
        System.out.println(MyPenent2.s);

        /*
        128

        sipush
         */
        System.out.println(MyPenent2.i);

        /*
        1

        i_const_1
         */
        System.out.println(MyPenent2.i);
    }
}

class MyPenent2 {
    public static String str = "hello world";
    public static final String str2 = "str2";
    public static final short s = 7;
    public static final int i = 128;
    public static final int m = 1;

    static {
        System.out.println("MyPenent2 static block");
    }
}
`
四、	
