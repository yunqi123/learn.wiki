`package classloader;

import java.util.UUID;

/*
1.当一个常量的值并非在编译期间可以确定的，那么其值就不会被放到调用类的常量池中，
这时在程序运行时，会导致主动使用这个常量所在的类，
 */

public class MyTest3 {
    public static void main(String[] args) {
        /*
        MyParent3 static block
        5235a2ea-5f26-45aa-b122-fa1caddca17c

        运行期常量，MyParent3被主动使用了
         */
        System.out.println(MyParent3.str);
    }
}

class MyParent3 {
    public static final String str = UUID.randomUUID().toString();

    static {
        System.out.println("MyParent3 static block");
    }
}
`