# E-Commerce App

A layered, object-oriented e-commerce simulation built in C# to practice clean domain design: separate layers for domain models, data access, business rules and custom exceptions, all driven from a console front end.

## Architecture

```
ECommerceApp/
├── classes/         # Domain models (Cliente, Produto, Pedido, CarrinhoDeCompras, Staff, Stock, ...)
├── Interfaces/       # Repository contracts (IClienteRepository, IProdutoRepository, ...)
├── Data/             # Repository implementations
├── RegrasNegocio/    # Business rules (cart totals, order rules)
├── Excecoes/         # Domain-specific exceptions (stock, not-found cases)
└── Store/Program.cs  # Console entry point
```

Each domain entity is accessed through an interface-backed repository, and domain-specific exceptions (`StockNaoSuficienteException`, `ClienteNaoEncontradoException`, `ProdutoNaoEncontradoException`, ...) replace generic error handling with explicit, typed failures.

## Covers

- Customers, staff and products as first-class domain entities
- Shopping cart and order placement, with business rules kept out of the entities themselves
- Stock control and discount handling
- Interface-driven repositories, so the storage layer can be swapped without touching business logic

## Tech stack

C# · .NET · OOP

## Running

Open `ECommerceApp.sln` in Visual Studio and run the `Store` project.

## Author

Guilherme Azeredo — [GitHub](https://github.com/azeredo-99) · [LinkedIn](https://www.linkedin.com/in/guilherme-azeredo-a11bb0254/)
