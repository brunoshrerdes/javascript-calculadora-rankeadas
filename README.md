
# 🎮 Calculadora de Partidas Rankeadas

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)
![DIO](https://img.shields.io/badge/DIO-Desafio_de_Código-blue?style=for-the-badge)

## 📖 Sobre o projeto

Projeto desenvolvido como parte dos desafios de programação da Digital Innovation One (DIO), com o objetivo de consolidar os conhecimentos nos fundamentos da linguagem JavaScript.

A aplicação consiste em uma calculadora de partidas ranqueadas que recebe a quantidade de vitórias e derrotas de um jogador, calcula seu saldo e determina seu nível de classificação.

O sistema possui uma interface interativa pelo terminal, permitindo que o usuário realize múltiplos cálculos durante a execução do programa.

## 🎯 Funcionalidades

- Menu interativo pelo terminal.
- Entrada da quantidade de vitórias e derrotas.
- Cálculo automático do saldo de vitórias.
- Classificação do nível do jogador.
- Exibição personalizada do resultado.
- Possibilidade de realizar novos cálculos.
- Encerramento da aplicação por escolha do usuário.

## 🏆 Sistema de classificação

O saldo de vitórias é calculado pela fórmula:

`Saldo = Vitórias - Derrotas`

A classificação é determinada de acordo com o saldo obtido:

| Nível | Saldo de vitórias |
| --- | --- |
| Ferro | Até 10 |
| Bronze | 11 a 20 |
| Prata | 21 a 50 |
| Ouro | 51 a 80 |
| Diamante | 81 a 90 |
| Lendário | 91 a 100 |
| Imortal | 101 ou mais |

## 🛠️ Tecnologias utilizadas

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

## 🧠 Conhecimentos aplicados

Durante o desenvolvimento deste projeto, foram praticados os seguintes conceitos:

- Declaração de variáveis e constantes.
- Operadores aritméticos, relacionais e lógicos.
- Estruturas de decisão com `switch case`.
- Estruturas de repetição com `while`.
- Declaração e utilização de funções.
- Programação assíncrona com `async` e `await`.
- Importação de módulos JavaScript.
- Entrada de dados com `node:readline/promises`.
- Saída de dados com `console.log()`.
- Concatenação de Strings.
- Versionamento de código com Git e GitHub.

## 📂 Estrutura do projeto

```text
javascript-calculadora-rankeadas/
├── src/
│   └── calc-partida-rankeadas.js
├── .gitignore
└── README.md
```

## 💻 Exemplo de execução

```text
Deseja calcular o Rank do seu Heroi?
1 - Sim
2 - Não
Digite o numero da opção desejada: 1

Digite o numero de vitórias: 85
Digite o numero de derrotas: 10

O Herói tem o saldo de vitórias de 75 e está no nível de Ouro

Deseja calcular o Rank do seu Heroi novamente?
1 - Sim
2 - Não
Digite o numero da opção desejada: 2

Obrigado por utilizar o sistema de cálculo de Rank do seu Heroi!
```

## 🚀 Como executar o projeto

### Pré-requisitos

- Node.js 22 ou superior.
- Git instalado, caso deseje clonar o repositório.

Não é necessário instalar dependências externas, pois a aplicação utiliza módulos nativos do Node.js.

### 1. Clone o repositório

```bash
git clone https://github.com/brunoshrerdes/javascript-calculadora-rankeadas.git
```

### 2. Acesse o diretório do projeto

```bash
cd javascript-calculadora-rankeadas
```

### 3. Execute a aplicação

```bash
node src/calc-partida-rankeadas.js
```

## 📚 Aprendizados

O desenvolvimento deste projeto contribuiu para aprimorar meus conhecimentos em lógica de programação e nos fundamentos da linguagem JavaScript.

A implementação de um menu interativo permitiu praticar estruturas de repetição, tomada de decisões e interação com o usuário pelo terminal.

Também foi possível explorar recursos de programação assíncrona e módulos nativos do Node.js, ampliando meus conhecimentos sobre o desenvolvimento de aplicações JavaScript.

Este projeto faz parte da minha jornada de aprendizado e preparação para atuar como Desenvolvedor Júnior.

## 🔮 Possíveis melhorias futuras

- Validação dos dados informados pelo usuário.
- Tratamento de entradas inválidas.
- Separação da lógica de cálculo da interface do terminal.
- Implementação de testes automatizados.

## 👨‍💻 Autor

**Bruno S. Shrerdes**

Estudante de Análise e Desenvolvimento de Sistemas pela UniCesumar e desenvolvedor em formação.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/brunoshrerdes)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bruno-shrerdes/)
