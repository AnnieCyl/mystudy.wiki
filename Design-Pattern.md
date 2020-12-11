# 设计模式
来源：https://www.liaoxuefeng.com/wiki/1252599548343744/1281319170474017
## 创建型模式
### 1. 工厂方法（Factory Method）

工厂方法的目的是使得创建对象和使用对象是分离的，并且客户端总是引用抽象工厂和抽象产品。

1. 定义工厂接口
```
public interface NumberFactory {
    Number parse(String s);
}
```
2. 编写实现工厂的实现类
```
public class NumberFactoryImpl implements NumberFactory {
    public Number parse(String s) {
        return new BigDecimal(s);
    }
}
```
3. 在工厂接口中定义一个静态方法来返回真正的子类
```
public interface NumberFactory {
    // 创建方法:
    Number parse(String s);

    // 获取工厂实例:
    static NumberFactory getFactory() {
        return impl;
    }

    static NumberFactory impl = new NumberFactoryImpl();
}
```
4. 在客户端中，只需要跟工厂接口进行交互
```
NumberFactory factory = NumberFactory.getFactory();
Number result = factory.parse("123.456");
```

静态工厂方法（Static Factory Method）：没有抽象工厂，而是通过静态方法直接创建实例对象。如：
```
public class NumberFactory {
    public static Number parse(String s) {
        return new BigDecimal(s);
    }
}
```
* 工厂方法可以隐藏创建产品的细节，且不一定每次都会真正创建产品，完全可以返回缓存的产品，从而提升速度并减少内存消耗。
* 总是引用接口而非实现类，能允许变换子类而不影响调用方，即尽可能面向抽象编程。

### 2. 抽象工厂
### 3. 生成器
### 4. 原型
### 5. 单例
## 结构型模式
### 1. 适配器
### 2. 桥接
### 3. 组合
### 4. 装饰器
### 5. 外观
### 6. 享元
### 7. 代理
## 行为型模式
### 1. 责任链
### 2. 命令
### 3. 解释器
### 4. 迭代器
### 5. 中介
### 6. 备忘录
### 7. 观察者
### 8. 状态
### 9. 策略
### 10. 模板方法
### 11. 访问者