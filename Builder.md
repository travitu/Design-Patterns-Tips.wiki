## Builderパターンとは
`Builder`とは建築業者や施工者などを意味する。オブジェクトの設定と生成を切り離すデザインパターンで、設定データは呼び出し元のコンポーネントから`Builderクラス`に渡され、`Builderクラス`がコンポーネントに代わってオブジェクトを生成することで、呼び出し元のコンポーネントが使用するオブジェクトの情報を知ることが少なくなり、オブジェクトの生成に必要な設定データやロジックを`Builderクラス`にまとめるようにする。

### メリット
* 複数のコンストラクタでオブジェクトの初期化をする場合に冗長になるのを抑えることができる。
* 設定データのデフォルト値の変更や初期化されるクラスの変更が容易になる。

### 利用シーン
* オブジェクトの生成が複雑で過程が冗長になったり、設定データのデフォルト値がアプリ全体に散らばらないようにしたい場合。
* オブジェクトの生成に大量の設定データが必要で、呼び出し元コンポーネントにすべての値が揃っているとは限らない場合。

### 利用すべきではないシーン
* オブジェクトの生成に必要なデータがインスタンスごとにそれぞれ異なる場合

## 実装例

#### クラス図
![java_builder_pattern](https://cloud.githubusercontent.com/assets/6576679/25769051/583d504a-324b-11e7-8dc4-7231d385dcc4.png)


* Builder.java
```Java
public interface Builder {
    void name(String name);
    void age(int age);
    void hobby(String hobby);

    People getResult();
}
```
* Director.java
```Java
public class Director {
    private Builder mBuilder;

    Director(Builder builder) {
        mBuilder = builder;
    }

    void construct() {
        mBuilder.name("名前");
        mBuilder.age(10);
        mBuilder.hobby("趣味");
    }
}
```
* ConcreteBuilder.java
```Java
public class ConcreteBuilder implements Builder {

    private People mPeople;

    public ConcreteBuilder() {
        mPeople = new People();
    }

    @Override
    public void name(String name) {
        mPeople.setName(name);
    }

    @Override
    public void age(int age) {
        mPeople.setAge(age);
    }

    @Override
    public void hobby(String hobby) {
        mPeople.setHobby(hobby);
    }

    @Override
    public People getResult() {
        if (mPeople.getName().isEmpty() || mPeople.getHobby().isEmpty()) {
            throw new NullPointerException();
        }
        return mPeople;
    }
}
```
* People.java
```Java
public class People {
    public String getName() {
        return mName;
    }

    public void setName(String name) {
        mName = name;
    }

    public int getAge() {
        return mAge;
    }

    public void setAge(int age) {
        mAge = age;
    }

    public String getHobby() {
        return mHobby;
    }

    public void setHobby(String hobby) {
        mHobby = hobby;
    }

    private String mName;
    private int mAge;
    private String mHobby;
}
```
* Client.java
```Java
public class Client {
    public static void main(String[] args) {
        Builder builder = new ConcreteBuilder();
        Director director = new Director(builder);
        director.construct();
        System.out.println("name:" + builder.getResult().getName());
        System.out.println("age:" + builder.getResult().getAge());
        System.out.println("age:" + builder.getResult().getHobby());
    }
}
```

### その他、参考情報など

* http://qiita.com/disc99/items/840cf9936687f97a482b
* http://www.bloguchi.info/1158
* http://www.ie.u-ryukyu.ac.jp/~e085739/java.it.3.html
* http://promamo.com/?p=4176
* Telescoping pattern  
http://codethataint.com/blog/telescoping-constructor-pattern-java/
