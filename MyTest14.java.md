package classloader;

import com.sun.jndi.toolkit.url.Uri;
import com.sun.jndi.toolkit.url.UrlUtil;

import java.io.IOException;
import java.net.URL;
import java.util.Enumeration;

/**
 * 1.调用ClassLoader的loadeClass()加载一个类，并不是对类的主动使用，不会导致类的初始化
 */
public class MyTest14 {
    static {
        System.out.println("MyTest14 static block");
    }

    public static void main(String[] args) throws ClassNotFoundException, IOException {
        /*
        MyTest14 static block
        sun.misc.Launcher$AppClassLoader@18b4aac2
         */
        ClassLoader loader = Thread.currentThread().getContextClassLoader();
        System.out.println(loader);

        /*
        file:/D:/workspace/jvm/target/classes/classloader/MyTest13.class
         */
        String resourceName = "classloader/MyTest13.class";
        Enumeration<URL> urls = loader.getResources(resourceName);
        while (urls.hasMoreElements()) {
            URL url = urls.nextElement();
            System.out.println(url);
        }

        /*
        sun.misc.Launcher$AppClassLoader@18b4aac2
        自定义的类默认由系统类加载器加载
         */
        Class<?> clazz = MyTest14.class;
        System.out.println(clazz.getClassLoader());

        /*
        null
        核心的类默认由根类加载器加载
        rt.jar包下的类由根类加载器加载
         */
        Class<?> clazz1 = String.class;
        System.out.println(clazz1.getClassLoader());
    }
}

class Child14 extends Parent14 {
    public static final int x = 3;
    static int b = 5;

    static {
        System.out.println("Child14 static block");
    }

}

class Parent14 {
    static int a = 4;

    static {
        System.out.println("Parent12 static block");
    }

    public static void doSomething() {
        System.out.println("Parent14 doSomething");
    }
}
