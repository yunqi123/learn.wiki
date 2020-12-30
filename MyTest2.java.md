package classloader;

/*
1.在编译阶段，常量会被存入调用这个常量的方法所在的类的常量池中。
本质上，使用常量并没有直接引用到定义常量的类，因此不会触发定义常量的类的初始化
2.javap -c .Class文件  反编译
3.助记符：rt.jar里的类去实现这些助记符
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
