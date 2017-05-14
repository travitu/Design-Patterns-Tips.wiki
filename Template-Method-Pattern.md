
## Template Method Patternとは
スーパークラスで処理手順の枠組みを作り、その手順で利用するメソッドをabstractメソッドで定義しておき、そのメソッドの処理をサブクラスで具体的に実装する。

### メリット
* 機能の拡張やカスタマイズをしたい場合に役立つ

### 利用シーン
* 処理手順は共通しているが、実装しているクラスによっては具体的な処理の内容が異なる場合
* 処理の流れは同じだが一部の処理内容が違う場合

### 利用すべきではないシーン
*

## 実装例

#### クラス図
![templatemethodsample](https://cloud.githubusercontent.com/assets/6576679/26034712/a7e405e2-38fb-11e7-8731-0c8450a0a57c.png)

* AbstractSample.java
```Java
public abstract class AbstractSample {

    // 処理手順の枠組みとなるメソッド
    public void templateMethod() {
        someMethodA();
        someMethodB();
        someMethodC();
    }

    abstract void someMethodA();
    abstract void someMethodB();
    abstract void someMethodC();
}
```
* ConcreteSample.java
```Java
public class ConcreteSample extends AbstractSample {

    @Override
    void someMethodA() {
        System.out.println("someMethodA");
    }

    @Override
    void someMethodB() {
        System.out.println("someMethodA");
    }

    @Override
    void someMethodC() {
        System.out.println("someMethodC");
    }
}
```
* Client.java
```Java
public class Client {
    public static void main(String[] args) {
        AbstractSample abstractSample = new ConcreteSample();
        abstractSample.templateMethod();
    }
}
```

### その他、参考情報など
* http://www.aerith.net/design/TemplateMethod-j.html
* http://www.ie.u-ryukyu.ac.jp/~e085739/java.it.14.html
* http://www.nulab.co.jp/designPatterns/designPatterns3/designPatterns3-1.html
* http://enterprisegeeks.hatenablog.com/entry/2014/09/01/094500
