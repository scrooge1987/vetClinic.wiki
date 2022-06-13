
**Entity framework** is technology that allows you manage your database without writing SQL queries using OOP approach.

![image](https://user-images.githubusercontent.com/98330987/173319625-100b3f8f-ba7e-4b6b-a1c2-f8748148a692.png)

# **Components**
By first, let's take a look to some EF components with what we will be dealing.
 
* **Context** is class, that represents session to our database. Context performs entity tracking,receives data from db and does changes to db.

* **DbSet** is collection that represents certain table of entity.

* **Model** is class, that represents entity. 

* **FluentAPI** is tool, that used for configuring models representation in database.Table in database will 
be generated based on FleuntAPI configuration.

# **Tracking**
   Tracking is useful feature of EF, that allows you track changes of concrete entity and apply these changes when `context.SaveChanges()` is called.

     Tracking in EF is enabled by default, but if you don't need track your entities (especially when you need entire collection of entities) you can call `.AsNoTracking()` this method will execute query _**directly**_ to database, to avoid tracking by DBContext.

  Also it's important to know that you can track only one unique _**instance**_ of entity. Entity's unique is provided by primary key of entity (Id). Like there can be only one instance with unique Id. It's called **Identity resolution**. 
  
