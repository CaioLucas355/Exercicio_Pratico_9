# 🏆 EP 09 – Coleção de Times

Implementação de Tipos Abstratos de Dados (TADs) em C, utilizando alocação dinâmica de memória e estruturas de dados para armazenar uma coleção de times do **Campeonato Computacional de Futebol**.

## 📌 Sobre o projeto

Este exercício consiste no desenvolvimento de dois Tipos Abstratos de Dados (TADs): `Team` e `TeamVec`.

O objetivo é cadastrar os times participantes do campeonato a partir de um arquivo CSV, armazenando suas informações em uma coleção dinâmica, sem a necessidade de definir previamente a quantidade de elementos.

Cada time possui um identificador, um nome e cinco estatísticas relacionadas ao seu desempenho. Inicialmente, todas as estatísticas são zeradas, pois o processamento das partidas será implementado em módulos futuros.

## ⚙️ Funcionalidades

- **Cadastro de times:** leitura dos dados de um arquivo `teams.csv`.
- **TAD Team:** representação de um time por meio de uma estrutura opaca, com funções de criação, acesso aos atributos e liberação de memória.
- **TAD TeamVec:** implementação de um vetor dinâmico de ponteiros para `Team`.
- **Alocação dinâmica:** expansão automática da capacidade do vetor utilizando `realloc`, dobrando seu tamanho sempre que necessário.
- **Tabela de classificação:** exibição dos times cadastrados e de suas respectivas estatísticas, preservando a ordem de leitura do arquivo.

## 📂 Estrutura do projeto

```text
EP09-Colecao-de-Times/
│
├── main.c       # Programa principal
├── team.h       # Interface do TAD Team
├── team.c       # Implementação do TAD Team
├── teamvec.h    # Interface do TAD TeamVec
├── teamvec.c    # Implementação do TAD TeamVec
├── teams.csv    # Arquivo com os dados dos times
├── Makefile     # Automação da compilação
└── README.md    # Documentação do projeto
```

## 🧩 Organização dos TADs

### Team

Responsável por representar individualmente cada time do campeonato.

A estrutura armazena os seguintes atributos:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | int | Identificador do time |
| `name` | string | Nome do time |
| `wins` | int | Número de vitórias |
| `draws` | int | Número de empates |
| `losses` | int | Número de derrotas |
| `goals_scored` | int | Gols marcados |
| `goals_conceded` | int | Gols sofridos |

A interface disponibiliza funções para criação, acesso individual aos atributos e destruição do registro.

### TeamVec

Responsável por armazenar uma coleção dinâmica de ponteiros para `Team`.

Suas principais operações são:

- `tv_create`: cria um vetor dinâmico.
- `tv_insert`: insere um novo time na coleção.
- `tv_size`: retorna a quantidade de elementos armazenados.
- `tv_get`: acessa um time a partir de sua posição.
- `tv_free`: libera a memória utilizada pelo vetor e seus elementos.

A capacidade do vetor é expandida automaticamente conforme a necessidade, utilizando `realloc` e dobrando seu tamanho quando todos os espaços disponíveis são ocupados.

## 📊 Cálculo da classificação

Embora o saldo de gols e a pontuação não sejam armazenados diretamente no registro de cada time, eles são calculados durante a exibição da tabela.

**Saldo de gols (S):**

```c
S = GM - GS;
```

**Pontos ganhos (PG):**

```c
PG = 3 * V + E;
```

Onde:
- `GM`: gols marcados.
- `GS`: gols sofridos.
- `V`: vitórias.
- `E`: empates.

Neste exercício, todas as estatísticas começam em zero.

## ▶️ Compilação e execução

O projeto pode ser compilado utilizando o `Makefile`:

```bash
make
```

Ou diretamente pelo compilador GCC:

```bash
gcc main.c team.c teamvec.c -o main
```

Para executar:

```bash
./main
```

Certifique-se de que o arquivo `teams.csv` esteja no mesmo diretório do executável.

## 📋 Exemplo de saída

```text
ID  Time            V   E   D   GM  GS  S   PG
0   JAVAlis         0   0   0   0   0   0   0
1   ESCorpiões      0   0   0   0   0   0   0
2   SemCTRL         0   0   0   0   0   0   0
3   GOrilas         0   0   0   0   0   0   0
4   PYthons         0   0   0   0   0   0   0
5   SeQueLas        0   0   0   0   0   0   0
6   NETunos         0   0   0   0   0   0   0
7   LOOPardos       0   0   0   0   0   0   0
8   RUSTicos        0   0   0   0   0   0   0
9   REACTivos       0   0   0   0   0   0   0
```

## 🎯 Conceitos trabalhados

- Tipos Abstratos de Dados (TADs).
- Encapsulamento e tipos opacos.
- Estruturas (`struct`) em linguagem C.
- Ponteiros e manipulação de memória.
- Alocação dinâmica com `malloc`, `realloc` e `free`.
- Vetores dinâmicos.
- Modularização e separação entre interface e implementação.
- Leitura e manipulação de arquivos CSV.

---

**Disciplina:** Estrutura de Dados  
**Atividade:** EP 09 – Coleção de Times  
**Linguagem:** C  
**Projeto:** Campeonato Computacional de Futebol
