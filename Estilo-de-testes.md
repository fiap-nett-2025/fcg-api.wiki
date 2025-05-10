# **Estrutura de um Teste Unitário** 🧪🦴

## Para Colar no Post-it 📝
Um Teste Unitário:
- ☝️ Verifica/Valida um comportamento (também conhecido como unitário)
- 🏃‍♂️ Faz isso RÁPIDO (é válido um teste unitário demorar minutos para rodar? Depende, mas precisa ser questionado 🧠)
- 🗳️ Faz isso de maneira ISOLADA (um teste não pode quebrar o outro)

## Nomeando Testes ✏️
- Optamos por seguir o padrão Given-When-Then escrevendo o nome dos testes **[MethodUnderTest]\_[Scenario]\_[Expected_Result]**, mas lembre-se:
  - Nomeie o teste como se você estivesse descrevendo o cenário para alguém que não seja programador, mas que precise entender o problema do domínio/negócio.
  - Separe as palavras por underscores. Isso tornará o teste mais legível, especialmente em nomes grandes.



```csharp
public class UsuarioTests
{
   [Fact]
   public void Renomear_QuandoPassarNovoNome_DeveAlterarNome() {...}

   [Fact]
   public void Renomear_QuandoPassarNovoNomeGrande_DeveAlterarNomeNormalizado() {...}
}
```


## Estrutura de um Teste 🦴
- Seguir estrutura do padrão AAA. Ou seja, separar o teste em três partes: arrange, act, e assert
- Evite multiplos arranges, act, e assert. Quando você vê multiplos acts separados por diferentes seções de asserts e, possivelmente, seções de arranges, isso significa que o teste verifica múltiplos comportamentos unitários.behavior.
- Evite `if` nos testes unitário. Isso é um anti-pattern - Um teste — seja unitário ou integrado — deve ser um simples sequência de passos sem bifurcação. Um `if` indica que o teste verifica mais de uma coisa de uma vez. 