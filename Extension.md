In order to add support for a new database, the only change that needs to be done for this component is the following:

Edit the method ```List<String> getSupportedDatabseList()``` contained in file Constants.java:

```java
...
public static final String NEW_DB="NEWDB";
public static List<String> getSupportedDatabseList(){
	...
	list.add(NEW_DB);
	return list;
}
```