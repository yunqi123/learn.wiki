package classloader;

/*
1.
 */
public class MyTest6 {
    public static void main(String[] args) {
        /*
        1
        1

        counter1、counter2在连接的准备阶段被赋予默认值0，singleton被赋予初始值null
        counter2在初始化阶段被赋予真正的初始值0，singleton会被赋予真正的初始值，此时会调用构造方法
         */
       Singleton singleton = Singleton.getInstance();
        System.out.println(Singleton.counter1);
        System.out.println(Singleton.counter2);

        /*
        1
        0
         */
        Singleton2 singleton2 = Singleton2.getInstance();
        System.out.println(Singleton2.counter1);
        System.out.println(Singleton2.counter2);
    }
}

class Singleton {
    public static int counter1;
    public static int counter2 = 0;
    private static Singleton singleton = new Singleton();
    private Singleton() {
        counter1++;
        counter2++;
    }

    public static Singleton getInstance() {
        return singleton;
    }
}

class Singleton2 {
    public static int counter1;
    private static Singleton2 singleton = new Singleton2();
    private Singleton2() {
        counter1++;
        counter2++;
    }

    public static int counter2 = 0;

    public static Singleton2 getInstance() {
        return singleton;
    }
}
