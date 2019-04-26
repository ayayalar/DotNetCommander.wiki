## Commander

Commander is a library that combines command pattern with DDD practices. 

```
PM> Install-Package DotNetCommander
```

Lets starts with some of the basic common terminology of Commander.

* **Request**: This is the input to the commander. It can be as simple as a DTO, view model, etc.
* **Model**: Represents the domain (sub-domain) aggregate root. Model must inherit from `AggregateRoot`
* **Command**: Command(s) is where your application logic is located. 
* **Commander** Orchestrates everything. It takes an input (`Request`), executes command(s), and returns an output which is the `Model`.

[![Build Status](https://dev.azure.com/ayayalar/ayayalar/_apis/build/status/ayayalar.Commander?branchName=master)](https://dev.azure.com/ayayalar/ayayalar/_build/latest?definitionId=4&branchName=master)

### Example:

`ProductInformationRequest.cs` represents the `Request` for the commander.
```csharp
class ProductInformationRequest
{
    public ProductInformationRequest(string name)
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
    public Product(long id)
    {
        Id = id;
    }

    public string Name { get; }
    public string Description { get; }
    public decimal Price { get; }
}
```

#### `Command` fetches the product information. 

```csharp
class BasicCommand : Command<ProductInformationRequest, Product>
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
var request = new ProductInformationRequest("Test");

var commander = new Commander<ProductInformationRequest, Product>(request);
var product = commander.Execute(BasicCommand.Instance(Repo.Instance()));
```