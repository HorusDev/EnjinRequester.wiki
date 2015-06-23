#### _What's the Enjin Requester?_
The Enjin Requester was a utility designed to give Java applications a more accessible.

#### _How do I use the Enjin Requester?_
**The major steps are:**
* [Adding as a Maven dependency](https://github.com/HorusDev/EnjinRequester/wiki/Using-the-Enjin-Requester#adding-as-a-maven-dependency)
* [Enabling the requester](https://github.com/HorusDev/EnjinRequester/wiki/Using-the-Enjin-Requester#enabling-the-requester)
* [Making use of the requester](https://github.com/HorusDev/EnjinRequester/wiki/Using-the-Enjin-Requester#making-use-of-the-requester)

## Adding as a Maven dependency
In case you didn't know, Maven is a great tool for working with and compiling third-party software. In terms of getting started with it, you should seek a tutorial. Most IDEs have Maven support out of the box.

        <repositories>
            ...
            <repository>
                <id>horus-mvn-repo</id>
                <url>http://repo.horusdev.com/content/repositories/public</url>
            </repository>
        </repositories>

        <dependencies>
            ...
            <dependency>
                <groupId>com.horusdev</groupId>
                <artifactId>enjinrequester</artifactId>
                <version>1</version>
                <scope>compile</scope>
            </dependency>

## Enabling the requester

```java
import com.horusdev.enjinrequester.EnjinRequester;

EnjinRequester.enable("http://yourenjinsite.com");
```

## Making use of the requester

Each category of the API is a class and you they're all static methods. For every API method that returns data, it returns a RequestResponse (object) and for every API method that returns nothing, it returns simply a RequestResult (enum). A RequestResponse contains both a RequestResponse value and the data if successful. It's always recommended that you verify the success.

For a detailed switch you can use (see the full source from [https://github.com/HorusDev/EnjinRequester/blob/master/src/test/java/com/horusdev/requestertest/Example.java](https://github.com/HorusDev/EnjinRequester/blob/master/src/test/java/com/horusdev/requestertest/Example.java)):

```java
switch (response.getResult()) {
            case SUCCESS:
                //It worked
                break;
            case ERROR:
                //Something went wrong, the full result of provided if debug was enabled when EnjinRequester was initialized
                return;
            case INVALID_PARAMS:
                //Something wrong was provided as the parameters of the method
                return;
            case WRONG_RESULT:
                //Nothing matched the query or multiple were found when there should have only been one
                return;
            case AUTH_FAIL:
                //An invalid key was used or that API is disabled
        }
```

On shorthand you can just use

```java
if (!response.isSuccessful())
            return;
```

In a complete method, it looks like (see the full source from [https://github.com/HorusDev/EnjinRequester/blob/master/src/test/java/com/horusdev/requestertest/Example.java](https://github.com/HorusDev/EnjinRequester/blob/master/src/test/java/com/horusdev/requestertest/Example.java)):

```java
     /**
     * Prints out the amount of points a user has
     *
     * @param name The user
     */
    private static void printPoints(String name) {
        RequestResponse<User> response = UserHelper.getUser(auth /*See full source*/, name, true);
        /*
        Gets the user using the the authentication prepared earlier, the username we want to use, and mention that name is of a character
         */

        switch (response.getResult()) {
            case SUCCESS:
                //It worked
                break;
            case ERROR:
                //Something went wrong, the full result of provided if debug was enabled when EnjinRequester was initialized
                return;
            case INVALID_PARAMS:
                //Something wrong was provided as the parameters of the method
                return;
            case WRONG_RESULT:
                //Nothing matched the query or multiple were found when there should have only been one
                return;
            case AUTH_FAIL:
                //An invalid key was used or that API is disabled
        }

        User user = response.getData();


        System.out.println(String.format("%s (ID: %d)'s point count is %d", user.getUsername(), user.getId(), Points.get(auth, user).getData()));
    }
```