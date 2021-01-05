package classloader;

/**
 * 1.加载顺序与初始化的顺序一致
 */
public class MyTest9 {
    static {
        System.out.println("MyTest9 static block");
    }

    public static void main(String[] args) {
        /*
        3
        常量放入常量池
        */
        System.out.println(Child9.x);

        /*
        MyTest9 static block
        Perant static block
        Child9 static block
        5
         */
        System.out.println(Child9.b);
    }
}

class Child9 extends Perent9{
    public static final int x = 3;
    static int b = 5;

    static {
        System.out.println("Child9 static block");
    }
}

class Perent9 {
    static int a = 4;

    static {
        System.out.println("Perant static block");
    }
}
