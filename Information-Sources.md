

## Extra Libraries
[TBD]

## Why LocalDateTime?
* Basically, the Date object is a [redacted] to use so they made it better.
* For documentation purposes, the main reason for choosing the Java 8 Date/Time API is it's Ease of use and Ease of Understanding over the previous Date object.

Examples of Use:
```java
LocalDate localDate = LocalDate.now();
LocalDate.of(2015, 02, 20);
LocalDate.parse("2015-02-20");

LocalDate tomorrow = LocalDate.now().plusDays(1);
localDateTime.minusHours(2);
DayOfWeek sunday = LocalDate.parse("2016-06-12").getDayOfWeek();
boolean leapYear = LocalDate.now().isLeapYear();

localDateTime.format(DateTimeFormatter.ofPattern("yyyy/MM/dd"));
String localDateString = localDateTime.format(DateTimeFormatter.ISO_DATE);
```
## How to use Firestore
Steps to connect to Firestore and query the tables:
1. Add the following line of code as an attribute for the class: 
	```java
	FirebaseFirestore db = FirebaseFirestore.getInstance();
	```
	Also need to add import statement for Firestore
	```java
	import com.google.firebase.firestore.FirebaseFirestore;
	```
2.  (Optional) If we are referencing the same collection can add the following:
	```java
	final CollectionReference collectionReference = db.collection(collectionName);
	```
3. Then need to define a Hashmap to be used as the data to be saved/added to the Database
	```java
	HashMap<String, Object> data = new HashMap<>();
	data.put("integer", 123);
	data.put("string", "hello world");
	data.put("date", localdate);
	```
4. See the list of example queires below. Can also add OnSuccess/Failure Listeners
	### Add/Update Query
	```java
	// Add with Document name as randomly-generated GUID
	collectionReference.add(data);
	
	// Add if documentName is not in the collection
	// Otherwise, it updates document equal to documentName
	collectionReference
		.document(documentName)
		.set(data);
	```
	### Delete Query
	```java
	collectionReference
		.document(documentName)
		.delete();
	```
	### Order By Query
	```java
	collectionReference
		.orderBy("date", Query.Direction.ASCENDING);
	```
	### Get Firestore generated ID
	```java
	String id = collectionReference.document().getId();
	data.put("id", id);
	collectionReference.document(id).set(data);
	```
5. Whenever there is an update to the Database, add the following event listener to get the up to date information:
	```java
	// 'this' will have this listener only run when the current activity is alive
	collectionReference.addSnapshotListener(this, new EventListener<QuerySnapshot>() {     
		@Override
		public void onEvent(@Nullable QuerySnapshot queryDocumentSnapshots, @Nullable FirebaseFirestoreException e) {  
		        for (QueryDocumentSnapshot doc : queryDocumentSnapshots){  
		              // doc.getId() is the name/ID of the document
		              // doc.getData().get(field_name)
		              // doc.getDateTime(field_name) if field is Timestamp in Firestore
		        }  
		}  
	});
	```
## Borrowed/Referenced Code
* [Firestore Login/Authentication](https://github.com/firebase/quickstart-android/tree/570f9c4c646bd7b519cd64897b56156751c56587/auth/app/src/main/java/com/google/firebase/quickstart/auth/java)
* [LocalDateTime Usage](https://www.baeldung.com/java-8-date-time-intro)
* [Factory Pattern](https://alvinalexander.com/java/java-factory-pattern-example)

Mohammad's Ridebook
* [OnClick Stubbing (Java)](https://github.com/TheBroMoe/kebbi-RideBook/blob/6706b2dea096029e57c39ed0b390f756309eaa70/code/KebbiRideBook/app/src/main/java/com/example/kebbi_ridebook/MainActivity.java#L70)
* [OnClick Stubbing (XML)](https://github.com/TheBroMoe/kebbi-RideBook/blob/6706b2dea096029e57c39ed0b390f756309eaa70/code/KebbiRideBook/app/src/main/res/layout/activity_main.xml#L35)

## Assets
* Firebase Firestore
* [Emoji Set](https://www.joypixels.com)

## References
* [Mockflow](https://mockflow.com/app/#Wireframe) used for UI Mockup and Storyboarding
* UML Designed using [PlantUML](http://plantuml.com)
