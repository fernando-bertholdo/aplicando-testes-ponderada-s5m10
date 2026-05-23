# Aplicando Testes — Ponderada da Semana 5 (Módulo 10)

> **Autor:** Fernando Bertholdo · **Turma:** 2026-1B-T13 · **Aula:** Extraindo métricas do pipeline de CI/CD (22/05/2026) — Prof. José Romualdo

Este repositório centraliza a entrega da AP do dia 22/05. A atividade pede a execução dos **três tipos de teste** apresentados no autoestudo do Renato Groffe ([Medium — Testes de Software com .NET 5](https://renatogroffe.medium.com/testes-de-software-com-net-5-exemplos-de-utiliza%C3%A7%C3%A3o-9b5514119ba2)), seguindo a orientação do professor: **fork de um repositório por tipo de teste**, executar os testes, anexar os prints aqui.

## TL;DR

| # | Tipo de teste | Stack | Fork executado | Resultado |
|---|---|---|---|---|
| 1 | **Unidade** (parametrizado) | xUnit (`[Theory]/[InlineData]`) | [`DotNet5-xUnit`](https://github.com/fernando-bertholdo/DotNet5-xUnit) | ✅ **6/6 passaram** em 2 ms |
| 2 | **Mock Objects** | Moq + xUnit + Fluent Assertions | [`DotNet5-Moq-xUnit-FluentAssertions`](https://github.com/fernando-bertholdo/DotNet5-Moq-xUnit-FluentAssertions) | ✅ **4/4 passaram** em 45 ms |
| 3 | **BDD / Especificação Executável** | SpecFlow + xUnit (Gherkin) | [`ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos`](https://github.com/fernando-bertholdo/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos) | ✅ **7/7 passaram** em 31 ms |

**Total: 17/17 testes executados com sucesso.**

## Ambiente de execução

Os testes foram executados localmente no macOS com **.NET SDK 9.0.306**. Os repositórios originais do Groffe usam `.NET 5`, que está fora de suporte desde maio/2022. Em cada fork, alterei o `<TargetFramework>` de `net5.0` para `net9.0` no `.csproj` — versão LTS atual, equivalente ao ambiente padrão do GitHub Codespaces.

Justificativa para `net9.0` em vez de `net10.0`:
- LTS estável e amplamente suportado pelas dependências antigas dos repos (xUnit 2.4.1, Moq 4.15.2, SpecFlow.xUnit 3.5.14)
- Equivalente em capacidades ao que o Codespaces atual oferece para projetos .NET
- Sem warnings/breakage de compatibilidade nos pacotes legados

## 1. Teste de Unidade — xUnit

**O que é.** Teste de unidade valida o comportamento de uma única função/método de forma isolada (sem depender de banco, API, rede etc). É o nível mais rápido da pirâmide de testes — feedback imediato, ideal pra rodar em todo commit do pipeline.

**Implementação no fork.** Uma única classe de teste (`TestesConversorTemperatura`) usa `[Theory]` + `[InlineData]` do xUnit para rodar **6 casos parametrizados** contra a função `ConversorTemperatura.FahrenheitParaCelsius`, que retorna `Math.Round((f - 32) / 1.8, 2)`.

**Fork:** [`fernando-bertholdo/DotNet5-xUnit`](https://github.com/fernando-bertholdo/DotNet5-xUnit) · pasta de testes: `Temperatura.Testes/`

### Cenários demonstrados

| Entrada (°F) | Esperado (°C) | Validação |
|---|---|---|
| **32 °F** | 0 °C | Ponto de congelamento da água — caso de borda inferior |
| **212 °F** | 100 °C | Ponto de ebulição da água — caso de borda superior |

Outros 4 casos cobrem valores intermediários (47°F → 8,33°C; 86°F → 30°C; 90,5°F → 32,5°C; 120,18°F → 48,99°C). O uso de `[InlineData]` permite que **uma única função de teste** valide múltiplas entradas, mantendo o código DRY e a saída do test runner clara.

### Execução

![Print do dotnet test no fork DotNet5-xUnit](docs/imgs/01-unit-test.png)

## 2. Mock Objects — Moq + xUnit + Fluent Assertions

**O que é.** Mock Objects são "dublês" de classes/interfaces reais que você programa para devolver respostas controladas. Servem para **isolar a unidade sob teste de dependências externas** (APIs, bancos, serviços de terceiros), evitando testes lentos, frágeis e não-determinísticos. **Fluent Assertions** complementa o xUnit adicionando assertions em estilo encadeado (`x.Should().Be(...)`) com mensagens de falha mais legíveis.

**Implementação no fork.** A classe `AnaliseCredito` depende de `IServicoConsultaCredito` (interface). Os testes injetam um `Mock<IServicoConsultaCredito>` configurado em **4 estados distintos**, cada um disparado por um CPF diferente. Isso cobre o grafo completo de comportamento da classe sem chamar nenhum serviço real.

**Fork:** [`fernando-bertholdo/DotNet5-Moq-xUnit-FluentAssertions`](https://github.com/fernando-bertholdo/DotNet5-Moq-xUnit-FluentAssertions) · pasta de testes: `ConsultaCredito.Testes/`

### Cenários demonstrados

| Cenário | Como o mock foi configurado | Resultado esperado |
|---|---|---|
| **CPF sem pendências** (`60487583752`) | `mock.Setup(...).Returns(() => new List<Pendencia>())` — retorna lista vazia | `StatusConsultaCredito.SemPendencias` |
| **Erro de comunicação** (`76217486300`) | `mock.Setup(...).Throws(new Exception("..."))` — lança exceção como se a API externa estivesse fora do ar | `StatusConsultaCredito.ErroComunicacao` |

Os outros 2 testes cobrem CPF inválido (mock retorna `null`) e CPF inadimplente (mock retorna lista com uma `Pendencia`). O ponto-chave é que **a classe `AnaliseCredito` não sabe que está conversando com um mock** — ela trata os 4 caminhos de forma idêntica ao que faria em produção.

### Execução

![Print do dotnet test no fork Moq](docs/imgs/02-mocks.png)

## 3. BDD com SpecFlow — Especificação Executável

**O que é.** BDD (*Behavior-Driven Development*) descreve o comportamento esperado do sistema em **linguagem natural estruturada** (Gherkin: `Dado / Quando / Então`). O **SpecFlow** traduz cada frase do `.feature` em uma chamada de método C# via `[Given]/[When]/[Then]` no Step Definition. O resultado: o mesmo arquivo `.feature` serve como **documentação executável** — PO/QA conseguem ler, e o test runner consegue validar.

**Implementação no fork.** O arquivo `CalculoJurosCompostos.feature` define **7 cenários de simulação financeira** (`SimulacaoJurosCompostos01` a `07`). Cada cenário descreve em Gherkin um empréstimo (valor, prazo, taxa) e o valor total esperado. O `CalculoJurosCompostosStepDefinition.cs` mapeia cada frase a um método que preenche variáveis ou chama `CalculoFinanceiro.CalcularValorComJurosCompostos`.

**Fork:** [`fernando-bertholdo/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos`](https://github.com/fernando-bertholdo/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos) · pasta de testes: `APIFinancas.Especificacoes/`

### Cenários demonstrados

**Cenário 1 — `SimulacaoJurosCompostos01`** (curto prazo, taxa baixa)

```gherkin
Dado que o valor o valor do empréstimo é de R$ 10.000,00
E que este empréstimo será por 12 meses
E que a taxa de juros é de 2,00% ao mês
Quando eu solicitar o cálculo do valor total a ser pago ao final do período
Então o resultado será 12.682,42
```

**Cenário 2 — `SimulacaoJurosCompostos06`** (longo prazo, taxa alta — stress de precisão)

```gherkin
Dado que o valor o valor do empréstimo é de R$ 25.000,00
E que este empréstimo será por 48 meses
E que a taxa de juros é de 6,00% ao mês
Quando eu solicitar o cálculo do valor total a ser pago ao final do período
Então o resultado será 409.846,79
```

### Correção aplicada no fork

O Step Definition original usava `Assert.Equal(expected, actual)` para comparar `double`, o que compara **bit-a-bit**. Esse approach falha por arredondamento IEEE 754 quando o cálculo envolve `Math.Pow` (caso clássico: `30598.88` esperado vs `30598.87954147902` calculado). Troquei pela sobrecarga com `precision=2`, adequada para valores monetários:

```csharp
// antes:  Assert.Equal(valorFinalEmprestimo, _valorCalculado);
// depois: Assert.Equal(valorFinalEmprestimo, _valorCalculado, 2);
```

Diff e justificativa no [commit `b1a0531`](https://github.com/fernando-bertholdo/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos/commit/b1a0531) do fork.

### Execução

![Print do dotnet test no fork SpecFlow](docs/imgs/03-bdd-specflow.png)

## Como reproduzir esta entrega

```bash
# Pré-requisito: .NET SDK 9+

# 1. Clone qualquer um dos forks
git clone https://github.com/fernando-bertholdo/DotNet5-xUnit
cd DotNet5-xUnit

# 2. (Apenas se ainda estiver em net5.0) atualize o TargetFramework
find . -name "*.csproj" -exec \
  sed -i '' 's|<TargetFramework>net5.0</TargetFramework>|<TargetFramework>net9.0</TargetFramework>|g' {} \;

# 3. Rode os testes
cd Temperatura.Testes      # ou ConsultaCredito.Testes / APIFinancas.Especificacoes
dotnet test --nologo
```

## Referências

- **Autoestudo (M1) — Renato Groffe:** [Testes de Software com .NET 5: exemplos de utilização](https://renatogroffe.medium.com/testes-de-software-com-net-5-exemplos-de-utiliza%C3%A7%C3%A3o-9b5514119ba2)
- **Repositórios originais (Renato Groffe):**
  - [DotNet5-xUnit](https://github.com/renatogroffe/DotNet5-xUnit)
  - [DotNet5-Moq-xUnit-FluentAssertions](https://github.com/renatogroffe/DotNet5-Moq-xUnit-FluentAssertions)
  - [ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos](https://github.com/renatogroffe/ASPNETCore5-REST_API-xUnit-SpecFlow-Swagger-Docker_JurosCompostos)
