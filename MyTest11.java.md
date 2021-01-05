package classloader;

public class MyTest11 {
    static {
        System.out.println("MyTest10 static block");
    }

    public static void main(String[] args) {
        /*
         MyTest10 static block
         Parent11 static block
         4
        */
        System.out.println(Child11.a);

        /*
        MyTest10 static block
        Parent11 static block
        Parent11 doSomething
         */
        Child11.doSomething();
    }
}

class Child11 extends Parent11 {
    public static final int x = 3;
    static int b = 5;

    static {
        System.out.println("Child11 static block");
    }

}

class Parent11 {
    static int a = 4;

    static {
        System.out.println("Parent11 static block");
    }

    public static void doSomething() {
        System.out.println("Parent11 doSomething");
    }
}
