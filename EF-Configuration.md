
**Entity framework** is technology that allows you manage your database without writing SQL queries using OOP approach.

# **Components**
By first, let's take a look to some EF components with what we will be dealing.
 
* **Context** is class, that represents session to our database. Context performs entity tracking,receives data from db and does changes to db.

* **DbSet** is collection that represents certain table of entity.

* **Model** is class, that represents entity. 

* **FluentAPI** is tool, that used for configuring models representation in database.Table in database will be generated based on FleuntAPI configuration.