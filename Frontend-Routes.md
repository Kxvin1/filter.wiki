## `/`
## Home page

```
Home Page: Show the Navigation Bar, a Search Bar, and the footer (no site functionality unless User is logged in)

CRUD Functionality Here: 
  - Read: Search
```

Layout example 

![1](https://i.imgur.com/ExUhxHA.jpeg)

***

## `/businesses/:businessId`
## Single Business Page

```
Create an Image, Read and Create, Update, and Delete Business Reviews

CRUD Functionality Here: 
  - Read: Specific Business
  - Create/Read/Update/Delete: Review (if they are logged in and created it)
  - Create: Image (if they are logged in)
  - Google Maps API
```

***

## `/your-businesses`
## The Logged In User's "Businesses" Page

```
User can Edit and Delete their Businesses. Shows a map of their Businesses. Users cannot view other profiles, which is why this page has no ID in the URL 

CRUD Functionality Here: 
  - Create/Read/Update/Delete: The User's Created Businesses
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
