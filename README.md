# Java TDD Money — Multi-Currency Example

[![Java CI with Maven](https://github.com/wendelcso/TDD-eng2/actions/workflows/ci.yml/badge.svg)](https://github.com/wendelcso/TDD-eng2/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![JUnit 5](https://img.shields.io/badge/JUnit-5.10.2-25A162?logo=junit5)
![Maven](https://img.shields.io/badge/Maven-Project-C71A36?logo=apachemaven)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

Implementação passo a passo do clássico estudo de caso **Multi-Currency Money**, proposto por **Kent Beck** nos capítulos 1 a 11 do livro *Test-Driven Development: By Example*, utilizando **Java** e **JUnit 5**.

Este repositório documenta a prática rigorosa do ciclo **Red → Green → Refactor**, com commits incrementais que preservam cada marco evolutivo da arquitetura até a eliminação completa de código duplicado.

---

## Ciclo TDD aplicado

1. **Red (Vermelho):** Escrever primeiro um teste automatizado que falha para o novo comportamento desejado.
2. **Green (Verde):** Escrever o código mínimo necessário para fazer o teste passar rapidamente.
3. **Refactor (Refatorar):** Melhorar o design e remover duplicações mantendo todos os testes passando.

---

## Evolução da Arquitetura (Histórico de Commits)

A sequência de commits do repositório reflete fielmente a evolução orientada a testes:

1. **Implementação inicial (`Dollar`)**: Criação da classe `Dollar` mínima e do primeiro teste (`testMultiplication`).
2. **Imutabilidade, `equals()` e classe `Franc`**: Transformação de `Dollar` em objeto imutável, introdução de `Franc` e extração da superclasse `Money` para compartilhar `amount` e `equals()`.
3. **Factory Methods**: Transformação de `Money` em classe abstrata e introdução dos métodos de fábrica `Money.dollar()` e `Money.franc()`, desacoplando os testes das subclasses.
4. **Abstração de Moeda (`currency`)**: Introdução do método `currency()` e subida dos construtores para a superclasse `Money`.
5. **Unificação em `Money`**: Promoção de `times()` e `equals()` baseado em moeda para `Money`, tornando-a concreta e eliminando por completo as subclasses redundantes `Dollar` e `Franc`.

---

## Estrutura do Projeto

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml                  # Integração contínua (Maven + JDK 17)
├── src/
│   ├── main/java/com/tdd/money/
│   │   └── Money.java              # Implementação unificada de Money
│   └── test/java/com/tdd/money/
│       └── MoneyTest.java          # Suíte de testes unitários com JUnit 5
├── .gitignore
├── LICENSE
├── pom.xml                         # Configuração Maven e dependências (JUnit 5)
└── README.md
```

---

## Como Executar os Testes

### Pré-requisitos
- **JDK 17+** instalado
- **Apache Maven** instalado

### Executando via Maven

```bash
git clone https://github.com/wendelcso/TDD-eng2.git
cd TDD-eng2
mvn test
```

---

## Referências e Créditos

- **Livro:** *Test-Driven Development: By Example* — Kent Beck (Capítulos 1 a 11)
- **Roteiro original:** [mtov/AulaPraticaTDD](https://github.com/mtov/AulaPraticaTDD) — Prof. Marco Tulio Valente (*Engenharia de Software Moderna*)
- **Adaptação da disciplina (ESII):** [alinebrito/AulaPraticaTDD-ESII](https://github.com/alinebrito/AulaPraticaTDD-ESII) — Prof.ª Aline Brito

---

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para mais informações.
