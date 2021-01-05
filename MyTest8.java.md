package classloader;

/*
1.当一个类被初始化时，它所实现的接口不会被初始化
2.在初始化一个接口时，不会先初始化它的父接口
 */
public class MyTest8 {
    public static void main(String[] args) throws ClassNotFoundException {
        /*
        null
        由根类加载器加载
         */
        Class<?> clazz = Class.forName("java.lang.String");
        System.out.println(clazz.getClassLoader());

        /*
        sun.misc.Launcher$AppClassLoader@18b4aac2
        由系统类加载器加载
         */
        Class<?> clazz2 = Class.forName("classloader.MyChild8");
        System.out.println(clazz2.getClassLoader());
    }
}

class MyChild8 {
    public static int b = 6;
    public static int c = 5;
}
