package classloader;

public class MyTest10 {
    static {
        System.out.println("MyTest10 static block");
    }

    public static void main(String[] args) {
        /*
        MyTest10 static block
        ++++++++++
        Parent10 static block
        ++++++++++
        4
        ++++++++++
        Child10 static block
        5
         */
        Parent10 parent10;
        System.out.println("++++++++++");
        parent10 = new Parent10();
        System.out.println("++++++++++");
        System.out.println(parent10.a);
        System.out.println("++++++++++");
        System.out.println(Child10.b);
    }
}

class Child10 extends Parent10{
    public static final int x = 3;
    static int b = 5;

    static {
        System.out.println("Child10 static block");
    }
}

class Parent10 {
    static int a = 4;

    static {
        System.out.println("Parent10 static block");
    }
}
