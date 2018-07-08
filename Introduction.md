## Commander

Commander is a small library combines command pattern, with DDD practices. 

Download here [DotNetCommander](https://www.nuget.org/packages/DotNetCommander/)

```
PM> Install-Package DotNetCommander -Version 1.1.0
```

I think it is best explained by an example.

### Example:

Lets starts with some of the basic common terminology of Commander.

* **Request**: This is the input to the commander. It can be as simple as a DTO, view model, etc.
* **Model**: Represent the domain (sub-domain) aggregate root. Model must inherit from `AggregateRoot`
* **Command**: Command(s) is where your application logic should be located. 
* **Commander** Orchestrates everything. It takes an input (`Request`), executes command(s), and returns an output which is the `Model`.

#### `RequestProductInformation.cs` represents the `Request` for the commander.
```csharp
class RequestProductInformation
{
    public RequestProductInformation(string name)
    {
        Name = name;
    }
    
    public string Name { get; }
}
```

#### `Product.cs` represents the `Model`. Notice inherits from `AggregateRoot`
```csharp
class Product : AggregateRoot
{
    public int Id { get; }
    public string Name { get; }
    public string Description { get; }
    public decimal Price { get; }
}
```

#### `Command` fetches the product information. 

```csharp
class BasicCommand : Command<RequestProductInformation, Product>
{
    private readonly Repo _repo;
    public static BasicCommand Instance(Repo repo) => new BasicCommand(repo);

    public BasicCommand(Repo repo)
    {
        _repo = repo;
    }
        
    public override Product Handle()
    {
        return _repo.GetProductByName(Request.Name);
    }
}
```

#### Execute commander
##### You can have multiple commands executed by the Commander. In our example there is just one that we created earlier.

```csharp
var request = new RequestProductInformation("Test");

var commander = new Commander<RequestProductInformation, Product>(request);
var product = commander.Execute(BasicCommand.Instance(Repo.Instance()));
```