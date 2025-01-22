# [ V1 ] First Step: user

## Requirements
### Functional
* Library: list of all classes
* Search: by name, style, teacher => returns a list of videos
* View a class
* Play a lesson
* User home page with 
  * class in progress (continue on… with next class)
  * a few suggestions and 
  * what’s new
* My Repertoire
* Save progress in the class

### Non-Functional 
* Real time smooth class player
* Video format adapted for user’s device
* Video resolution adapted for user’s network
* Low latency library loading
* Low latency home page loading

## Core Entities
- User
- Class/Lessons
- User Repertoire / History

## API / Interfaces
* `GET /userHomePage` (userAUTH in header)
* `GET /userRepertoire` (userAUTH in header)
* `GET /class/{classId}`
* `GET /playLesson/{lessonId}`
* `PUT /saveClassStatus{classId}?fields=offset` just JSON with status changed? (automaticcaly add to repertoire) (userAUTH in header)
* `PUT /addToRepertoire/{classId}` (userAUTH in header)

## High Level Design
```mermaid
graph LR;
    client((Client))-->server[Onestep Server];
    client-- "GET /video/{videoId}" -->video["Video <br> Service"];
    server-->DB[("DB <br> MongoDB")];
    server-->blob[("Blob Storage s3 <br> (videos, pictures, thumbnails)")];
```

### Why MongoDB
* **Flexibity**: each class, chapter, or lesson might have varying structures.
* **Nested Structure**: hierarchical data and nested structures management for your classes with chapters and lessons.
* **Querying**: deeply nested data is straightforward and efficient. MongoDB's aggregation framework allows for complex queries and transformations.
* **Querying Pattern + Serialization**: we usually want the whole object everytime, classes and user repertoire so it make sense to have it stored as a document VS in different tables where we would have to make join query most of the time. 

## Simple Data Model
### Class
```json
{
  "_id": ObjectId,  
  "name": String,  
  "description": String,
  "version": Number,  // Numeric version for tracking updates
  "tags": [String],  // Array of strings for categorization or search (e.g., tags)
  "difficulty": String,  // (e.g., beginner, intermediate, advanced)
  "lessons": [ 
     { 
       "title": String,  
       "description": String,  
       "duration": Number, 
       "videoUrl": String,  // URL pointing to the lesson video
     }
   ]
}
```

### Repertoire
```json
{
  "_id": ObjectId,
  "classId": ObjectId,
  "userId": ObjectId,  
  "name": String,  
  "description": String,
  "version": Number,  // Numeric version for tracking updates
  "tags": [String],  // Array of strings for categorization or search (e.g., tags)
  "difficulty": String,  // (e.g., beginner, intermediate, advanced)
  "status": String  // In progress, completed, archived
  "nextLesson": Number // lesson index in the array of the next lesson to be played or the one in progress (to display on the home page)
  "lessons": [ 
     { 
       "title": String,  
       "description": String,  
       "duration": Number, 
       "videoUrl": String,  // URL pointing to the lesson video
       "offset": Number     // Video player offset to resume where left off.
       "status": String    // not started, in progress, completed
     }
   ]
}
```
User
```json
{
  "_id": ObjectId,
  "username": String,
  "email": String,
  "name": String,
  "preferences": [String] // Style preferences: display on home page as suggestions
}
```

# Unsorted Thoughts
Teacher => extra role adds menu to administer classes
