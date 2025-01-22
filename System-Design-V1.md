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
- Class
- Lesson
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
    server-->DB[("DB <br>  Dynamo/MongoDB")];
    server-->blob[("Blob Storage s3 <br> (videos, pictures, thumbnails)")];
```

## Simple Data Model
Class 
{
  id:string
  title:string
  lessons: list<lesson> {title:string, video:s3-link}
} 


Repertoire
{
   id:string
   userId:string
   class: {
       - classId:string
       : 
  { 
     title:string
     lessons: list<lesson>
   } 
}


# Unsorted Thoughts
Teacher => extra role adds menu to administer classes
