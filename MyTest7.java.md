package classloader;

import java.util.Random;
import java.util.UUID;

/*
1.当一个类被初始化时，它所实现的接口不会被初始化
2.在初始化一个接口时，不会先初始化它的父接口
 */
public class MyTest7 {
    public static void main(String[] args) {
        /*
        6
        初始化一个类时，并不会初始化它所实现的接口
         */
        System.out.println(MyChild7.b);

        /*
        MyParent7 invoke
        Thread[Thread-0,5,main]

        初始化一个接口时，并不会初始化它的父接口
         */
        System.out.println(MyParent7.thread);
    }
}

interface MyParent7 extends MyGrandPa {
    Thread thread = new Thread() {
        {//与静态代码块类似，先于构造方法执行。区别是：每生成一个实例时，此代码块都会执行一次。
            System.out.println("MyParent7 invoke");
        }
    };
}

class MyChild7 implements MyParent7 {
    public static int b = 6;
    public static int c = 5;
}

interface MyGrandPa {
    Thread thread = new Thread() {
        {//与静态代码块类似，先于构造方法执行。区别是：每生成一个实例时，此代码块都会执行一次。
            System.out.println("MyGrandPa invoke");
        }
    };
}
