package classloader;

import java.util.Random;
import java.util.UUID;

/*
1.当一个接口再初始化时，并不要求其父接口都完成了初始化。只有在真正使用到父接口的时候（如引用接口中定义的常量），才会初始化（存疑！！）
 */
public class MyTest5 {
    public static void main(String[] args) {
        /*
        6
        常量被放入调用方法所在的类的常量池中
         */
        System.out.println(MyChild5.b);

        /*
        5
        常量被放入调用方法所在的类的常量池中
         */
        System.out.println(MyChild5.a);

        /*
        编译成功后，删除MyParent5的.class文件删除后运行，报错
         */
        System.out.println(MyChild5.c);

        /*
        编译成功后，删除MyChild5的.class文件后运行，报错
         */
        System.out.println(MyChild5.d);
    }
}

interface MyParent5 {
    int a = 5;
    int d = new Random().nextInt(4);
    String str = UUID.randomUUID().toString();
}

interface MyChild5 extends MyParent5 {
    int b = 6;
    int c = new Random().nextInt(3);
}
