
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

  Also it's important to know that you can track only one unique _**instance**_ of entity. Entity's unique is provided by primary key of entity (Id). Like there can be only one instance with unique Id. It's called **Identity resolution**. <a href = "https://docs.microsoft.com/en-us/ef/core/querying/tracking#identity-resolution">Check more</a>

 Entity can have states. Query to database will be generated based on these states.
* Added: entity is being tracked by the context but does not yet exist in the database(INSERT command)
* Modified: entity is already exists in database and it was modified.(UPDATE command)
* Deleted: entity exists in database, but when we call `.OnSaveChanges()` it will be deleted from database(DELETE command)
* Unchanged: entity is tracked, but all changes won't be applied.
* Detached: entity is not tracked by context.

# **How to configure Entity framework**
So let's start configuring EF in our API. It's better to write all EF related code in separate project.
1.  Firstly, create a class library project in your solution

![image](https://user-images.githubusercontent.com/98330987/173336160-bbbd922d-3d12-4051-a6ec-726c69dccf25.png)

2. Delete the default class and add following folders

![image](https://user-images.githubusercontent.com/98330987/173338631-afe90358-078b-45be-944f-c7c3ef609bec.png)

3. Install necessary packages

![image](https://user-images.githubusercontent.com/98330987/173339913-a95f320d-20eb-495a-a5bb-89a318040290.png)
 
4. Add context class in folder Context

``` c#

public class SandboxContext : DbContext
    {
        public DbSet<Item> Items { get; set; }

        public SandboxContext(DbContextOptions<SandboxContext> options)
            : base(options) { }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);

            modelBuilder.ApplyConfigurationsFromAssembly(GetType().Assembly);
        }
    }
  

```

Here, we have overridden `OnModelCreating` method for adding FluentAPI configurations, that we will discuss in next step. Method `modelBuilder.ApplyConfigurationsFromAssembly(GetType().Assembly)` will load all configurations automatically.

5. Let's configure FluentAPI. In this tutorial we are using some simple class like that:
``` c#

public class Item
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public int Amount { get; set; }
    }

``` 

Create ItemConfiguration in Configurations folder and write following code: 

```c#
public void Configure(EntityTypeBuilder<Item> builder)
        {
            builder
                .HasKey(item => item.Id);

            builder
                .Property(item => item.Name)
                .HasMaxLength(60);

            builder.ToTable("Items");
        }

```
In configuration class we can configure structure of our entity representation table. We can set keys,
additional information about properties and relationships between tables.This configuration will be applied to migration when we create migration.
  
