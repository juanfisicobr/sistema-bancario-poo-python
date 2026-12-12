# Modelando o Sistema Bancário em POO com Python

Projeto desenvolvido para o desafio prático da trilha de **Python** da [Digital Innovation One (DIO)](https://www.dio.me/), evoluindo o sistema bancário procedural (baseado em dicionários e funções) para uma arquitetura orientada a objetos fiel ao diagrama de classes UML proposto.

---

## Objetivo do Projeto

Substituir o armazenamento de clientes e contas em dicionários por objetos bem definidos, aplicando os pilares de **Programação Orientada a Objetos (POO)** em Python e integrando toda a modelagem ao menu interativo no terminal (**Desafio Extra**).

---

## Modelo UML

- **Diagrama Editável no Figma**: [Diagrama UML - Sistema Bancário POO](https://www.figma.com/design/dOBTHKJ6GMCgn3JoPhzsuA/Diagrama-UML---Sistema-Banc%C3%A1rio-POO?node-id=0-1)

![Diagrama UML do Sistema Bancário](./img/diagrama_uml.svg)

### Estrutura de Classes

| Classe / Interface | Papel na Arquitetura |
| :--- | :--- |
| `Transacao` (`ABC`) | Interface abstrata que define o contrato (`valor` e `registrar(conta)`) para operações financeiras. |
| `Deposito` e `Saque` | Implementações concretas de `Transacao` que executam a operação na conta e a registram no histórico em caso de sucesso. |
| `Historico` | Composição responsável por armazenar a lista cronológica de transações realizadas em uma conta (tipo, valor e data/hora). |
| `Conta` | Classe base com atributos encapsulados (`_saldo`, `_numero`, `_agencia`, `_cliente`, `_historico`), `@properties` de leitura, método de fábrica `nova_conta()` e operações `sacar()` / `depositar()`. |
| `ContaCorrente` | Especialização de `Conta` que adiciona regras de negócio de limite por saque (`R$ 500,00`) e limite de quantidade de saques (`3`). |
| `Cliente` | Gerencia o endereço e a lista de contas vinculadas (`adicionar_conta`), além de disparar transações (`realizar_transacao`). |
| `PessoaFisica` | Especialização de `Cliente` contendo `nome`, `data_nascimento` e `cpf`. |

---

## Conceitos de POO e Melhorias Aplicadas

- **Abstração e Interfaces (`abc.ABC` / `@abstractmethod`)**: contrato uniforme para qualquer tipo de transação bancária.
- **Encapsulamento (`@property`)**: proteção do estado interno da conta (`_saldo`, `_historico`, `_limite`, etc.).
- **Herança e Polimorfismo**: `PessoaFisica` herda de `Cliente`; `ContaCorrente` especializa `Conta` sobrescrevendo `sacar()` com `super().sacar(valor)`.
- **Composição e Agregação**: cada `Conta` possui sua própria instância de `Historico`, e cada `Cliente` agrega uma ou mais `Conta`s.
- **Seleção de Múltiplas Contas**: quando um cliente possui mais de uma conta cadastrada, o menu permite escolher em qual conta realizar o depósito, saque ou consulta de extrato.
- **Tratamento Resiliente de Entradas**: normalização automática de CPF (aceitando pontuação como `123.456.789-00` ou apenas dígitos) e leitura segura de valores monetários com ponto ou vírgula (`150.50` ou `150,50`).

---

## Funcionalidades do Menu

- `[d]` **Depositar** — Realiza depósitos de valores positivos na conta do cliente.
- `[s]` **Sacar** — Efetua saques respeitando saldo disponível, limite por operação (`R$ 500,00`) e limite de saques (`3`).
- `[e]` **Extrato** — Exibe todas as movimentações com data/hora e o saldo atual da conta.
- `[nu]` **Novo usuário** — Cadastra um cliente (`PessoaFisica`) validando unicidade de CPF.
- `[nc]` **Nova conta** — Cria uma nova `ContaCorrente` (agência padrão `0001` e numeração sequencial) vinculada a um cliente existente.
- `[lc]` **Listar contas** — Lista todas as contas cadastradas com agência, número e titular.
- `[q]` **Sair** — Encerra a execução do sistema.

---

## Demonstração de Execução

### 1. Cadastro de Cliente (`PessoaFisica`) e Validação de CPF Único
Cadastro normalizando o CPF formatado e impedindo duplicidade para o mesmo documento:

![Cadastro de novo usuário](./img/novo_usuario.png)

![Validação de CPF já cadastrado](./img/conta_existe.png)

### 2. Listagem de Contas Correntes (`ContaCorrente.__str__`)
Exibição das contas vinculadas ao cliente com agência padrão `0001` e numeração sequencial:

![Listagem de contas](./img/conta.png)

### 3. Depósito com Seleção entre Múltiplas Contas
Ao identificar mais de uma conta vinculada ao CPF, o sistema permite selecionar a conta de destino antes de registrar a transação `Deposito`:

![Depósito com seleção de conta](./img/deposito.png)

### 4. Saque e Regras de Negócio da `ContaCorrente`
Bloqueio automático ao ultrapassar o limite por saque (`R$ 500,00`) seguido de um saque válido aprovado:

![Tentativa de saque acima do limite](./img/saque.png)

![Saque realizado com sucesso](./img/saque2.png)

### 5. Extrato Detalhado (`Historico`)
Histórico registrando apenas as transações efetivadas, com data/hora e saldo atualizado da conta:

![Extrato da conta](./img/extrato.png)

---

## Como Executar

Pré-requisito: **Python 3.10+** instalado.

```bash
python desafio.py
```

---

## Referência

- [Repositório Oficial da Trilha Python - DIO](https://github.com/digitalinnovationone/trilha-python-dio)
