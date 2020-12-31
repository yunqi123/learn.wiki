package classloader;

import java.util.UUID;

/*
1.对应数组实例来说，其类型是由JVM在运行期动态生成的，表示为[Lclassloader.MyParent4这种形式。动态生成的类型其父类型就是Object。
对于数组来说，JavaDoc经常将构成数组的元素称为Component，实际上就是将数组降低一个维度后的类型。
2.助记符
anewarray：创建一个引用类型的数组，并将其引用值压入栈顶
newarray：创建一个指定的原始类型的数组，并将其引用值压入栈顶
3.当创建一个数组类型的实例时，并不表示对数组当中元素的主动使用，仅表示创建一个数组的实例，这个实例的类型由JVM在运行期创建出来
 */
public class MyTest4 {
    public static void main(String[] args) {
        /*
        MyParent4 static block

        生成类的实例会导致对类的主动使用
         */
        MyParent4 myParent4 = new MyParent4();

        /*
        引用类型的数组
        class [Lclassloader.MyParent4
        class java.lang.Object

        JVM在运行期创建出来的数组类型，类似动态代理类型
         */
        MyParent4[] myParent4s = new MyParent4[1];
        System.out.println(myParent4s.getClass());
        System.out.println(myParent4s.getClass().getSuperclass());

        /*
        class [[Lclassloader.MyParent4
        class java.lang.Object
         */
        MyParent4[][] myParent4s1 = new MyParent4[1][1];
        System.out.println(myParent4s1.getClass());
        System.out.println(myParent4s1.getClass().getSuperclass());

        /*
        原生类型的数组
        class [I
        class java.lang.Object
         */
        int[] ints = new int[1];
        System.out.println(ints.getClass());
        System.out.println(ints.getClass().getSuperclass());
    }
}

class MyParent4 {
    public static final String str = UUID.randomUUID().toString();

    static {
        System.out.println("MyParent4 static block");
    }
}
