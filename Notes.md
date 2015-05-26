1. Create a new meteor application

2. Create a collections folder

3. Define the collections for our application

- Restaurants Collection

A restaurant document looks like:

```javascript
{
	name: String
	avgCost: Number
	style: String
}
```
- Dishes Collection
```javascript
{
	description: String
	cost: Number
}
```
- Reviews Collection
```javascript
{
	text: String,
	numOfStars: Number
}
```
4. Install Schema pacakge

https://github.com/aldeed/meteor-collection2

5. Create the Schema for each of our collections

5a. Create a folder for each collection

5b. Create a Collection.js file in each folder

5c. Create normal mongo collection

5d. Create schema

6. Test our schema

7. Basic Collection Operations

There are five main things:

- insert -> add a new document into the collection
- update -> changes 1 or more of the fields on an existing document
- remove -> delete an existing document
- find -> grabs every document for that collection
- findOne -> grabs a single document

8. Create insert and update templates

8a. Add new files

8b. Install the autoform package

https://github.com/aldeed/meteor-autoform

8c. Created our insert template using the autoform package