Domain Events are used to communicate your changes explicitly. Commands can raise and handle domain events.

#### Example:

##### Following command fetches the product information, updates its price and raises an event.
```csharp
class SaveProductInformation: Command<Request, Model>
{
    private readonly Repo _repo;

    public SaveProductInformation(Repo repo)
    {
        _repo = repo;
    }

    public override Product Handle()
    {            
        var model = _repo.GetProduct(Request.Id);
        model.Update(Request.Price);
        
        RaiseEvent(new PriceChangedEvent(model.Id, model.Price)));

        return model;
    }
}
```

##### Following command handles the raised event.
```csharp
class CommandUpdateProductPriceCategory: Command<Request, Model>
{
    // Register command to handle raised event.
    public override void Init() => HandleEvent<PriceChangedEvent>();

    public CommandUpdateProductPriceCategory(Repo repo)
    {
        _repo = repo;
    }

    public override Product Handle()
    {
        // Get event data.
        var @event = GetEvent<PriceChangedEvent>();

        _repo.UpdateProductPriceCategory(@event.Id, @event.Price)

        return null;
    }
}
```