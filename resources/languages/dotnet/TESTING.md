# Testing in .NET

Guide to unit and integration testing for .NET applications.

## Index

- [1. The AAA Pattern (Arrange, Act, Assert)](#1-the-aaa-pattern-arrange-act-assert)
- [2. xUnit (Fact vs Theory)](#2-xunit-fact-vs-theory)
- [3. Mocking with Moq](#3-mocking-with-moq)
- [4. Integration Tests](#4-integration-tests)

## 1. The AAA Pattern (Arrange, Act, Assert)
The golden structure for any unit test.

```csharp
[Fact]
public void Add_ShouldReturnCorrectResult()
{
    // Arrange
    var calculator = new Calculator();
    var a = 2;
    var b = 3;

    // Act
    var result = calculator.Add(a, b);

    // Assert
    Assert.Equal(5, result);
}
```

## 2. xUnit (Fact vs Theory)
- **[Fact]**: Used when the test always has the same result and does not need parameters.
- **[Theory]**: Used when you want to test the same method with different inputs. Used together with `[InlineData]`.

```csharp
[Theory]
[InlineData(1, 2, 3)]
[InlineData(-1, -2, -3)]
[InlineData(0, 0, 0)]
public void Add_WithVariousInputs_ShouldReturnCorrect(int a, int b, int expected)
{
    var calc = new Calculator();
    var result = calc.Add(a, b);
    Assert.Equal(expected, result);
}
```

## 3. Mocking with Moq
When your code depends on a database, external API, or service, you use a "Mock" to simulate the behavior and isolate the test.

```csharp
// Example with Moq
var mockRepo = new Mock<IDriverRepository>();
mockRepo.Setup(r => r.GetById(1)).Returns(new Driver { Name = "Max Verstappen" });

var service = new DriverService(mockRepo.Object);
var result = service.GetDriverName(1);

Assert.Equal("Max Verstappen", result);
```

## 4. Integration Tests
They test the whole application (database, APIs, etc.) without using Mocks.
- **Testcontainers**: Starts a Docker container (e.g., SQL Server, PostgreSQL) during the test and destroys it at the end.
- **WebApplicationFactory**: Creates an in-memory test server to test Controllers and APIs.
