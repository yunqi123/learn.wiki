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