## Builderパターンとは

## 実装例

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