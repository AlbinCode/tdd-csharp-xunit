# Test-driven development in C#

A collection of C# components built test-first with **xUnit** and **NSubstitute**. The focus is on writing the test before the code, isolating external dependencies with mocks and facades, and covering edge cases such as invalid input.

![C#](https://img.shields.io/badge/C%23-.NET-512BD4) ![xUnit](https://img.shields.io/badge/tests-xUnit-blue) ![NSubstitute](https://img.shields.io/badge/mocking-NSubstitute-orange) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

## What is covered

| Component | What the tests verify |
| --- | --- |
| Bank account | Deposits, withdrawals and balance, rejecting zero and negative amounts |
| Booking system | Available time slots and booking rules, plus a facade over the core logic |
| Weather client | Async HTTP calls tested with a mocked `HttpMessageHandler` |
| Inventory manager | Adding, removing and tracking stock, out-of-stock checks |
| String processor | Sanitizing, case conversion and comparisons |
| Calculator and object validator | Core operations and validation rules |

## Techniques

- Red, green, refactor for every feature
- Interfaces (`IBookingSystem`, `IWeatherClient`) so dependencies can be replaced in tests
- Mocks and stubs with NSubstitute
- A custom `MockHttpMessageHandler` to test HTTP code without network calls
- Facades that keep tests focused on one responsibility

## Run the tests

```bash
git clone https://github.com/AlbinCode/tdd-csharp-xunit.git
cd "tdd-csharp-xunit/TDD Assignment Abbe"
dotnet test
```

You can also open the solution in Visual Studio and run everything from Test Explorer.

## Project structure

```
Classes/       Production code (BankAccount, BookingSystem, WeatherClient, ...)
Facade/        Facades for the booking system and weather client
Interfaces/    Abstractions used for mocking
Test/          xUnit test classes, one per component
TestHelpers/   MockHttpMessageHandler
```
