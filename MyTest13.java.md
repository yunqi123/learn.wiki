package classloader;

/**
 * 1.调用ClassLoader的loadeClass()加载一个类，并不是对类的主动使用，不会导致类的初始化
 */
public class MyTest13 {
    static {
        System.out.println("MyTest13 static block");
    }

    public static void main(String[] args) throws ClassNotFoundException {
        /*
        MyTest13 static block
        sun.misc.Launcher$AppClassLoader@18b4aac2
        sun.misc.Launcher$ExtClassLoader@1540e19d
        null
         */
        ClassLoader loader = ClassLoader.getSystemClassLoader();
        System.out.println(loader);
        while (null != loader) {
            loader = loader.getParent();
            System.out.println(loader);
        }
    }
}

class Child13 extends Parent13 {
    public static final int x = 3;
    static int b = 5;

    static {
        System.out.println("Child13 static block");
    }

}

class Parent13 {
    static int a = 4;

    static {
        System.out.println("Parent12 static block");
    }

    public static void doSomething() {
        System.out.println("Parent13 doSomething");
    }
}
