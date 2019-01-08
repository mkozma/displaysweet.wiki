The solution requires a:
Schema
using
Entity Framework (to SQL Server?)
Navigation:
   stores components in a tree form 
   <= 8 components at toot level 
   <= 7 components at first level
   has a foreign key to components
   uses a guid as an primary key
Components 
  stores the components that navigation uses
  relationship maintained by id of component
  After the first level, the sub components can be a collection of objects

Tasks:
Create a Visual Studio project -> DotNet Core console application to hold the navigation and component classes
Add Entity Framework Core
Create the component class
Create the DB Context
Add initial migration
Create the database
Add the navigation class
create the relationship
Update db

Create a webAPI project
Create a components controller
Create the POST action




