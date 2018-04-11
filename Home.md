# MongoUnitOfWork
This is a step-by-step walkthrough on how to use MongoUnitOfWork.  
You will need to have visual studio 2010 or above installed.  
### Create the Application
We will create a new Console Application as follows:
1. Open Visual Studio  
2. **File** -> **New** -> **Project**  
3. Select **Console Application**  
4. Enter **MongoUOWSample** as the name  
5. Select **OK**

### Create the Entities
We will create a simple model for two classes: Library and Book.  
1. Go to **Project** >> **Add Item...** 
2. Select **Class** and name it _Entities.cs_ 
3. Click **Add** and add the following two classes:
```
using System.Collections.Generic;
using Mongo.Data.Entity;

public class Library : EntityBase
{
    public string Name { get; set; }
    public List<Book> Books { get; set; }

    public Library()
    {
        Books = new List<Book>();
    }
}

public class Book : EntityBase
{
    public string Name { get; set; }
    public long ISBN { get; set; }
    public string Author { get; set; }
    public int Edition { get; set; }
    public string Publisher { get; set; }
    public string Published { get; set; }
    public string Type { get; set; }
}

```

### Create the Context
Now we will bring our MongoUnitOfWork from nuget  
1. Go to **Project**
2. Select **Manage NuGet Packages**
3. Select the **Online** tab
4. Search for **MongoUnitOfWork** in the search box
5. Click **MongoUnitOfWork** package
6. Click **Install**

Add a using statement for Mongo.Data.Entity at the top of _Entities.cs_.

`using Mongo.Data.Entity;`

Add the following below the Book class in _Entities.cs_

```
public class LibraryContext : MongoContext
{
    public MongoRepository<Library> Libraries { get; set; }        
    public MongoRepository<Book> Books { get; set; } 

    public Library() 
    {
        Books = new List<Book>();
    }
}
```
### Add Configuration 
1. Go to **Project** >> **Add Item...**
2. Select **Application Configuration File** and click **Add**
3. A file called **App.config** will be added to your project
4. Edit the file to make sure it looks like this:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <connectionStrings>
    <add name="MongoConnection" connectionString="mongodb://localhost:27017/MongoUnitOfWorkSample" />
  </connectionStrings>
</configuration>
```

### Use MongoUnitOfWork
Now we will create a new instance of LibraryContext in the Main method in Program.cs as shown below to perform some CRUD (create, read, update and delete) operations.

```
class Program
{
    static void Main(string[] args)
    {
        // Save a single entity
        var library = new Library
        {
            Name = "Donald Ekong Library"
        };

        libraryContext.Libraries.Add(library);
        libraryContext.Commit();

        // Save multiple entities
        var book1 = new Book
        {
            Name = "Efective Java",
            ISBN = 9780134685991,
            Author = "Joshua Bloch",
            Edition = 3,
            Publisher = "Addison-Wesley Professional",
            Published = "January 2018",
            Type = "Non-fiction"
        };

        var book2 = new Book
        {
            Name = "Python Crash Course: A Hands-On, Project-Based Introduction to Programming",
            ISBN = 9781593276034,
            Author = "Eric Matthes",
            Edition = 1,
            Publisher = "No Starch Press",
            Published = "November 2015",
            Type = "Non-fiction"
        };

        var book3 = new Book
        {
            Name = "Clean Code: A Handbook of Agile Software Craftsmanship",
            ISBN = 9780132350884,
            Author = "Robert C. Martin",
            Edition = 1,
            Publisher = "Prentice Hall",
            Published = "August 2008",
            Type = "Non-fiction"
        };

        var book4 = new Book
        {
            Name = "The Great Alone: A Novel",
            ISBN = 9780312577230,
            Author = "Kristin Hannah",
            Edition = 1,
            Publisher = "Holtzbrinck Publishers",
            Published = "February 2018",
            Type = "Fiction"
        };

        var book5 = new Book
        {
            Name = "The Hideaway",
            ISBN = 9780718084226,
            Author = "Lauren K. Denton",
            Edition = 3,
            Publisher = "Thomas Nelson",
            Published = "April 2017",
            Type = "Fiction"
        };

        var book6 = new Book
        {
            Name = "Take Me With You",
            ISBN = 9781477820018,
            Author = "Catherine Ryan Hyde",
            Edition = 1,
            Publisher = "Lake Union Publishing",
            Published = "July 2014",
            Type = "Fiction"
        };

        libraryContext.Books.Add(new Book[] { book1, book2, book3, book4, book5, book6 });
        libraryContext.Commit();

        // Update entity
        library.Books.AddRange(new Book[] { book1, book2, book3 });
        libraryContext.Libraries.Update(library);
        libraryContext.Commit();

        // Delete entity
        libraryContext.Books.Delete(book6);
        libraryContext.Commit();

        // Get all books
        var allBooks = libraryContext.Books.Get().ToList();

        // Get all books with name, author and Id
        var booksWithNameAuthorAndId = libraryContext.Books.Get().Include(x => x.Name, x => x.Author).ToList();

        // Get all books without author
        var booksWithoutAuthor = libraryContext.Books.Get().Exclude(x => x.Author).ToList();

        // Get all books with name and author without Id
        var booksNameAndAuthorWithoutId = libraryContext.Books.Get().ExcludeOneIncludeMany(x => x.Id, x => x.Name, x => x.Author).ToList();

        // Get all cached books
        var allCachedBooks = libraryContext.Books.GetCachedData();

        // Get a book by Id
        var bookById = libraryContext.Books.Collection.Get(x => x.Id == book1.Id).FirstOrDefault();

        // Get all books published in 2018
        var booksPublishedIn2018 = libraryContext.Books.Collection.Get(x => x.Published.Contains("2018")).ToList();

        // Get all non-fiction books with first edition
        var nonFictionBooksWithFirstEdition = libraryContext.Books.Collection.Get(x => x.Type.ToLower() == "non-fiction" && x.Edition == 1).ToList();

        var libraries = libraryContext.Libraries.Collection.Get().ToList();
        Print(libraries);
        Print("Books in database", allBooks);
        Print("Books published in 2018", booksPublishedIn2018);
        Print("Non-fiction books with first edition", nonFictionBooksWithFirstEdition);
        Console.ReadKey();
    }

    private static void Print(List<Library> libraries)
    {
        Console.WriteLine("Library in database");
        for (int i = 0; i < libraries.Count; i++)
        {
            Console.WriteLine(i + 1 + ". " + libraries[i].Name);
            Print("Books in " + libraries[i].Name, libraries[i].Books);
        }
        Console.WriteLine();
    }

    private static void Print(string title, List<Book> books)
    {
        Console.WriteLine(title);
        for (int i = 0; i < books.Count; i++)
        {
            Console.WriteLine(i + 1 + ". " + books[i].Name);
        }
        Console.WriteLine();
    }
}
```
You can now run the application and your output should be like this:
```
Library in database
1. Donald Ekong Library
Books in Donald Ekong Library
1. Efective Java
2. Python Crash Course: A Hands-On, Project-Based Introduction to Programming
3. Clean Code: A Handbook of Agile Software Craftsmanship


Books in database
1. Efective Java
2. Python Crash Course: A Hands-On, Project-Based Introduction to Programming
3. Clean Code: A Handbook of Agile Software Craftsmanship
4. The Great Alone: A Novel
5. The Hideaway

Books published in 2018
1. Efective Java
2. The Great Alone: A Novel

Non-fiction books with first edition
1. Python Crash Course: A Hands-On, Project-Based Introduction to Programming
2. Clean Code: A Handbook of Agile Software Craftsmanship
```
You can download [Robo 3T](https://robomongo.org/download) to view the database and collections.

### Attributes

By default MongoUnitOfWork uses a connectionstring named MongoConnection but you can choose to use your own connectionstring by specifying the name in the MongoContext constructor like this:

```
public class LibraryContext : MongoContext 
{
    public LibraryContext():base("myConnectionStringName") 
    {
    }

    public MongoRepository<Library> Libraries { get; set; }
    public MongoRepository<Book> Books { get; set; }
}
```
All collections saved to the database are created from the default connectionstring name or the one specified in the MongoContext constructor in the configuration file. To create a collection to a different database, we add the _Collection_ attribute passing the connectionstring name to the connectionName parameter like this:

```
public class LibraryContext : MongoContext 
{
    [Collection(connectionName: "myConnectionStringName")]
    public MongoRepository<Library> Libraries { get; set; }
}
```

And also by default, the Collection name is the MongoRepository&lt;T&gt; property name in the MongoContext class. To choose a different collection name, we pass the collection name to the name parameter of the _Collection_ attribute like this:

```
public class LibraryContext : MongoContext 
{
    [Collection(name:”Lib”, connectionName: "myConnectionStringName")]
    public MongoRepository<Library> Libraries { get; set; }
}
```

### Multi Document Transaction

MongoUnitOfWork supports multi-document transactions using two-phase commit as described [here](https://docs.mongodb.com/manual/tutorial/perform-two-phase-commits/). To perform multi-document transactions, we pass true to the commit method of the LibraryContext instance like this:

```
var library = new Library
{
    Name = "Donald Ekong Library"
};

libraryContext.Libraries.Add(library);
libraryContext.Commit(true);
```