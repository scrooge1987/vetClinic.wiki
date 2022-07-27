# Installation
Before creating any validators, you will need to add twoo packages in your project:
* `dotnet add package FluentValidation`
* `dotnet add package FluentValidation.AspNetCore`
# Creating a simple validator
Lets assume that we have a Customer class:
```c#
public class Customer
{
  public int Id { get; set; }
  public string Surname { get; set; }
  public string Forename { get; set; }
  public decimal Discount { get; set; }
  public string Address { get; set; }
}
```
To define a set of validation rules for this class we need to inherite from `AbstractValidator<Customer>`:
```c#
using FluentValidation;

public class CustomerValidator : AbstractValidator<Customer> 
{
}
```
The validation rules themselves should be defined in the validator class’s constructor.

To specify a validation rule for a particular property, call the `RuleFor` method, passing a lambda expression that indicates the property that you wish to validate. For example, to ensure that the Surname property is not null, the validator class would look like this. You can also chain multiple validators together for the same property:

```c#
using FluentValidation;

public class CustomerValidator : AbstractValidator<Customer>
{
  public CustomerValidator()
  {
    RuleFor(customer => customer.Surname)
        .NotNull()
        .NotEqual("foo");
  }
}
```
Validators can be re-used for complex properties. For example, imagine you have two classes, Customer and Address:
```c#
public class Customer 
{
  public int Id { get; set; }
  public string Surname { get; set; }
  public string Forename { get; set; }
  public decimal Discount { get; set; }
  public string Address { get; set; }
  public Address Address { get; set; }
}

public class Address 
{
  public string Line1 { get; set; }
  public string Line2 { get; set; }
  public string Town { get; set; }
  public string County { get; set; }
  public string Postcode { get; set; }
}
```
Than, you define an AdressValidatior:
```c#
public class AddressValidator : AbstractValidator<Address> 
{
  public AddressValidator()
  {
    RuleFor(address => address.Postcode).NotNull();
    //etc
  }
}
```
And then re-use the AddressValidator in the CustomerValidator definition:
```c#
public class CustomerValidator : AbstractValidator<Customer> 
{
  public CustomerValidator()
  {
    RuleFor(customer => customer.Name)
        .NotNull();
    RuleFor(customer => customer.Address)
        .SetValidator(new AddressValidator());
  }
}
```
If you want to validate a collection, you need to use `RuleForEach` method(this example assumes that Customer has many adresses):
```c#
public class CustomerValidator : AbstractValidator<Customer> 
{
  public CustomerValidator() 
  {
    RuleFor(customer => customer.Name)
        .NotNull();

    RuleForEach(x => x.Addresses)
        .ChildRules(adress=> 
        {
            adress
                .RuleFor(x => x.Line1)
                .NotNull();
        });   
 
    RuleForEach(customer => customer.Addresses)
        .SetValidator(new AddressValidator());
  }
}
```
You can also define a message, that will be shown when validation fails:
```c#
public class CustomerValidator : AbstractValidator<Customer> 
{
  public CustomerValidator() 
  {
    RuleFor(customer => customer.Name)
        .NotNull()
        .WithMessage("Please ensure you have entered your customer name")
        .MaxLength(255)
        .WithMessage("Please ensure your customer name is shorter than 255 symbols");
  }
}

```
# Registering a validator
Before you pass your Customer or Adress parameter to you controller method you need to register you validator, in order to use explicit validation. You can just include all the validators from your assembly with the following code in Program.cs:
```c#
buildel.Services.AddValidatorsFromAssemblyContaining<CustomerValidator>();
```
But you can also register every single validator by yourself:
```c#
buildel.Services.AddScoped<IValidator<Customer>, CustomerValidator>();
```
You can also use implicit validation (you still need to regisrer all the used validators):
```c#
public class CustomerController : ControllerBase 
{
  private IValidator<Customer> _validator;

  public PeopleController(IValidator<Customer> validator) 
  {
    // Inject our validator and also a DB context for storing our person object.
    _validator = validator;
  }

  [HttpPost]
  public async Task<IActionResult> Create(Customer customer) 
  {
    ValidationResult result = await _validator.ValidateAsync(customer);

    if (!result.IsValid) 
    {
        foreach(var failure in results.Errors)
        {
            //Process all the validation errors here
        }
    }
   ...

  }
}
```


