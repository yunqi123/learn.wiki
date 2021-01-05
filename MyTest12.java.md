package classloader;

/**
 * 1.调用ClassLoader的loadeClass()加载一个类，并不是对类的主动使用，不会导致类的初始化
 */
public class MyTest12 {
    static {
        System.out.println("MyTest12 static block");
    }

    public static void main(String[] args) throws ClassNotFoundException {
        /*
        MyTest12 static block
        class classloader.Child12
        --------------
        Parent12 static block
        Child12 static block
        class classloader.Child12

        加载类不会导致类的初始化
        反射会导致类的初始化
         */
        ClassLoader loader = ClassLoader.getSystemClassLoader();
        Class<?> clazz = loader.loadClass("classloader.Child12");
        System.out.println(clazz);
        System.out.println("--------------");
        clazz = Class.forName("classloader.Child12");
        System.out.println(clazz);
    }
}

class Child12 extends Parent12 {
    public static final int x = 3;
    static int b = 5;

    static {
        System.out.println("Child12 static block");
    }

}

class Parent12 {
    static int a = 4;

    static {
        System.out.println("Parent12 static block");
    }

    public static void doSomething() {
        System.out.println("Parent12 doSomething");
    }
}
