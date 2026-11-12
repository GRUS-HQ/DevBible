# Testing in .NET

Guia de testes unitários e de integração para aplicações .NET.

## Índice

- [1. O Padrão AAA (Arrange, Act, Assert)](#1-o-padrão-aaa-arrange-act-assert)
- [2. xUnit (Fact vs Theory)](#2-xunit-fact-vs-theory)
- [3. Mocking com Moq](#3-mocking-com-moq)
- [4. Testes de Integração](#4-testes-de-integração)

## 1. O Padrão AAA (Arrange, Act, Assert)
A estrutura de ouro para qualquer teste unitário.

```csharp
[Fact]
public void Soma_DeveRetornarResultadoCorreto()
{
    // Arrange (Preparar)
    var calculadora = new Calculadora();
    var a = 2;
    var b = 3;

    // Act (Agir)
    var resultado = calculadora.Somar(a, b);

    // Assert (Verificar)
    Assert.Equal(5, resultado);
}
```

## 2. xUnit (Fact vs Theory)
- **[Fact]**: Usa-se quando o teste tem sempre o mesmo resultado e não precisa de parâmetros.
- **[Theory]**: Usa-se quando queres testar o mesmo método com diferentes inputs. Usa-se em conjunto com `[InlineData]`.

```csharp
[Theory]
[InlineData(1, 2, 3)]
[InlineData(-1, -2, -3)]
[InlineData(0, 0, 0)]
public void Soma_ComVariosInputs_DeveRetornarCorreto(int a, int b, int esperado)
{
    var calc = new Calculadora();
    var result = calc.Somar(a, b);
    Assert.Equal(esperado, result);
}
```

## 3. Mocking com Moq
Quando o teu código depende de uma base de dados, API externa ou serviço, usas um "Mock" para simular o comportamento e isolar o teste.

```csharp
// Exemplo com Moq
var mockRepo = new Mock<IDriverRepository>();
mockRepo.Setup(r => r.GetById(1)).Returns(new Driver { Name = "Max Verstappen" });

var service = new DriverService(mockRepo.Object);
var result = service.GetDriverName(1);

Assert.Equal("Max Verstappen", result);
```

## 4. Testes de Integração
Testam a aplicação inteira (base de dados, APIs, etc.) sem usar Mocks.
- **Testcontainers**: Sobe um contentor Docker (ex: SQL Server, PostgreSQL) durante o teste e destrói-o no fim.
- **WebApplicationFactory**: Cria um servidor de testes em memória para testar Controllers e APIs.

