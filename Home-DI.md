This fork contains improvements to the dependency injection system. The idea is to be able to inject a bean with `@Bean` without knowing at compile time the exact implementation class. This is usefull when working on library projects.


Here is an example of how it works


Lets say that in my library project I have an interface

```java
public interface SomeInterface {
    void doStuff();
}
```

This interface needs to be implemented by the user of my library, but I want to be able to inject objects of the interface in the library implementation like this :

```java
@EBean
public class LibraryBean {
    @Bean
    SomeInterface injectedBean;
    
    // use injectedBean
}
```

The current AA implementation would complain because there is no known implementation of `SomeInterface` when compiling `MyLibraryBean`. Once this PR is accepted, not anymore ! For this to work, the library user has to do 3 things

First, implement the interface (or the abstract class)

```java
@EBean // if you want to use the ECreator, see below
public class ClientBean implements SomeInterface {
    @Override
    void doStuff() {
        // do complicated stuff
    }
}
```

Second, create an implementation of the interface `org.androidannotations.api.CreatorFacade.Creator`. Two new annotations `@ECreator` and `@Creates` are provided to help in this task 

```java
@ECreator // will create a ClientCreator_ class 
public interface ClientCreator extends CreatorFacade.Creator {
    @Creates(ClientBean.class)
    SomeInterface getSomeInterface(Context context);
}
```

Finally, register the creator with the `CreatorFacade.addCreator` static method. This can be donne easily with the `creators` field of the `@EApplication` annotation

```java
@EApplication(creators = ClientCreator.class)
public class ClientApplication extends Application {

}
```

And that's it ! The `ClientBean` implementation will be injected in the `SomeInterface` field of the `LibraryBean`.

If we need to get an instance of `SomeInterface` somewhere in the library code, we can use the following code instead of the `getInstance_` static method (as no AA class is generated for `SomeInterface`

```java
SomeInterface bean = CreatorFacade.getBean(SomeInterface.class, context);
```

This is a first step in implementing #883

I've been using this code in production for more that a year and a half, and didn't get any problems with it. 

