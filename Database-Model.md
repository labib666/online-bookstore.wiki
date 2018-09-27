# Database Model

The database models in this page are described in MSON: https://apiblueprint.org/documentation/mson/tutorial.html.

## User

+ _id (ObjectID)
+ name (String)
+ username (String)
+ email (String)
+ password (String)
+ isModerator (Boolean)
+ createdAt (Date)
+ updatedAt (Date)

## Book

+ _id (ObjectID)
+ title (String)
+ author (String)
+ ISBN (String)
+ details (String)
+ image (String)
+ createdAt (Date)
+ updatedAt (Date)

## Booking

+ _id (ObjectID)
+ user_id (ObjectID)
+ book_id (ObjectID)
+ quantity (Number)
+ status (String)
+ createdAt (Date)
+ updatedAt (Date)

## Rating

+ _id (ObjectID)
+ user_id (ObjectID)
+ book_id (ObjectID)
+ rating (Number)
+ review (String)
+ createdAt (Date)
+ updatedAt (Date)

## Category

+ _id (ObjectID)
+ category_name (String)
+ book_id (ObjectID)
+ createdAt (Date)
+ updatedAt (Date)

## Token

+ _id (ObjectID)
+ token (String)
+ createdAt (Date)
+ updatedAt (Date)