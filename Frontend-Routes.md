## `/`
## Home page

```
Home Page: Show the Navigation Bar, a Search Bar, the top 3-4 businesses, and the footer (no site functionality unless User is logged in)

CRUD Functionality Here: 
  - Read: Search
```

Layout example 

![1](https://i.imgur.com/ExUhxHA.jpeg)

***

## `/businesses/:businessId`
## Single Business Page

```
Create/Read/Delete an Image, Create/Read/Update/Delete their Reviews

CRUD Functionality Here: 
  - Read: Business
  - Create/Read/Update/Delete: Review (if they are logged in and created it)
  - Create/Read/Delete: Image (if they are logged in and have sufficient privileges to delete business images)

  - Create/Read/Update/Delete: Businesses (if they have sufficient privileges)
    - Clicking Edit will redirect them to a page with forms to Update their Business Information
    - Clicking Delete will popup a modal that will ask if they really want to delete their Business page 

  - Google Maps API
```

***

## `/search`
## The User's Search Results Page

```
View Search Results. Will show a big map and all results that met the search criteria

Functionality Here: 
  - Read: Businesses
  - Google Maps API
```

***

## `/directions/:businessId`
## Map Directions to the Businesses' location

```
View directions. Will show a big map and how far in miles and how long by car it takes to reach the business

Functionality Here: 
  - Google Maps API
```

***

## `/page-not-found`
## 404 Page

If a user navigates to a page that doesn't exist, display this:
![](https://i.imgur.com/iVx0VVZ.png)
