# **Ferramentas para Construção de Testes** 🧪⚗️

## Framework para execução de Testes: 
**[Xunit](https://github.com/xunit/xunit)**
O <span>xUnit.</span>net é um framework de testes unitários gratuito e de código aberto projetado especificamente para o .NET Framework, .NET Core e Mono.

Principais Características:

- Sintaxe expressiva: O XUnit oferece uma sintaxe limpa e legível para escrever testes, tornando-os fáceis de entender e manter.
- Foco nos testes: Mantém o framework em si leve, concentrando-se na funcionalidade central de executar testes.
- Descoberta e Execução: O XUnit descobre automaticamente os testes dentro do seu projeto e os executa de forma eficiente.
- Extensível: O framework permite personalização por meio de extensões para necessidades específicas de teste.
- Integração com ferramentas populares: O XUnit se integra perfeitamente com IDEs populares como Visual Studio e executores de teste como dotnet test.

## Framework para Mock: 
**[NSubstitute](https://github.com/nsubstitute/NSubstitute)**
O NSubstitute é um framework de teste de código aberto para C# que facilita a criação de testes unitários para classes que dependem de outras classes. Ele fornece uma maneira de criar objetos substitutos que simulam o comportamento das dependências de uma classe, permitindo que você teste a classe em isolamento.

## Ferramenta para gerar dados (Stub): 
**[Bogus](https://github.com/bchavez/Bogus)**
Bogus é um gerador de dados falsos simples e leve para C#, F# e VB.NET. É baseado e portado do famoso faker.js. O Bogus pode ser usado para gerar dados falsos para uma variedade de tipos de dados.

**[AutoFixture](https://github.com/AutoFixture/AutoFixture)**
O AutoFixture é uma biblioteca open-source para .NET projetada para minimizar a fase de "Organização" do seu padrão de Testes Unitários (AAA) para maximizar a manutenabilidade. Seu objetivo principal é permitir que os desenvolvedores se concentrem no que está sendo testado em vez de como configurar o cenário de teste, facilitando a criação de grafos de objetos contendo dados de teste. Entre outros recursos, oferece uma implementação genérica do padrão Test Data Builder.

## Ferramenta para escrita mais fluente de Asserts: 
**[Fluent Assertions](https://github.com/fluentassertions/fluentassertions)** - DEPRECATED
FluentAssertions é um framework de testes de código aberto para C# que facilita a escrita de asserções claras e expressivas em seus testes unitários. Ele fornece uma API fluente que permite que você especifique o estado esperado de um objeto de forma natural e fácil de ler.


[xUnit.net](https://xunit.net/)

O Assert no xUnit é uma classe estática usada para verificar condições em testes unitários. Ele fornece métodos para validar se os resultados de uma operação atendem às expectativas. Caso a condição não seja atendida, o teste falha.