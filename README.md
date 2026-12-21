

# A-Maze-ing

## 1. Sobre o projecto

O **A-Maze-ing** é um projecto desenvolvido no âmbito do currículo da 42. O seu objectivo é construir um gerador de labirintos em Python, capaz de criar estruturas aleatórias, validar a sua coerência, encontrar caminhos e apresentar uma representação visual do resultado.

O programa deverá receber um ficheiro de configuração, gerar um labirinto de acordo com os parâmetros fornecidos, encontrar um caminho válido entre a entrada e a saída, guardar o resultado num ficheiro e apresentar o labirinto ao utilizador.

O projecto será desenvolvido por dois membros, com responsabilidades divididas por áreas técnicas.

### Objectivos principais

- Gerar labirintos aleatórios.
- Permitir a reprodução de um labirinto através de uma seed.
- Suportar os modos `PERFECT=True` e `PERFECT=False`.
- Garantir que o labirinto respeita as regras de conectividade e coerência das paredes.
- Encontrar o caminho mais curto entre a entrada e a saída.
- Exportar o labirinto utilizando uma representação hexadecimal.
- Apresentar o labirinto visualmente.
- Permitir interacções durante a execução.
- Criar um módulo de geração reutilizável noutros projectos.

---

# 2. Organização da equipa

O trabalho está dividido em duas áreas principais.

| Membro   | Username   | Responsabilidade                                               |
| -------- | ---------- | -------------------------------------------------------------- |
| Pessoa 1 | `lufranci` | Geração e lógica interna do labirinto                          |
| Pessoa 2 | `isamagal` | Configuração, algoritmos auxiliares, exportação e visualização |

A divisão permite que os dois membros desenvolvam componentes diferentes, mantendo uma integração organizada.

## 2.1. Pessoa 1 — lufranci

### Responsável pela geração do labirinto

O principal objectivo desta parte é desenvolver o mecanismo responsável por criar a estrutura interna do labirinto.

#### Responsabilidades

**1. Estrutura de dados**

Definir como o labirinto será representado internamente.

Estudar e decidir:

- Como representar uma célula.
- Como representar as quatro paredes.
- Como identificar as coordenadas de cada célula.
- Como representar a matriz do labirinto.
- Como identificar células visitadas e não visitadas.

**2. Algoritmo de geração**

Pesquisar, escolher e implementar um algoritmo capaz de gerar labirintos aleatórios.

Estudar especialmente:

- Depth-First Search (DFS).
- Backtracking recursivo e iterativo.
- Randomized Prim's Algorithm.
- Randomized Kruskal's Algorithm.

A escolha final deverá ser feita em conjunto, considerando os requisitos do projecto e a possibilidade de implementar os dois modos de geração.

**3. Modo PERFECT**

Quando `PERFECT=True`, o labirinto deve possuir exactamente um caminho possível entre a entrada e a saída.

Isto significa que não podem existir ciclos no percurso do labirinto.

**4. Modo normal**

Quando `PERFECT=False`, o labirinto deve funcionar como um tabuleiro semelhante ao Pac-Man.

Deverá garantir:

- Todas as áreas de circulação são alcançáveis.
- Os quatro cantos e o centro são corredores abertos.
- Existem pelo menos dois percursos independentes.
- Os becos sem saída devem ser raros.
- Não devem existir grandes áreas abertas de 3x3.

**5. Coerência estrutural**

Garantir que:

- As células não ficam isoladas.
- As paredes entre células vizinhas são coerentes.
- Os limites exteriores respeitam as regras do subject.
- A entrada e a saída são válidas e diferentes.
- A seed permite reproduzir o resultado.

**6. Módulo reutilizável**

Implementar a classe principal `MazeGenerator`, que deverá permitir gerar e disponibilizar a estrutura do labirinto.

O módulo deverá permitir:

- Criar uma instância com parâmetros personalizados.
- Gerar um labirinto.
- Consultar a estrutura gerada.
- Consultar a entrada e a saída.
- Aceder a uma solução válida.

A classe deverá ser suficientemente independente para ser utilizada noutro projecto.

---

## 2.2. Pessoa 2 — isamagal

### Responsável pela configuração, processamento, exportação e visualização

O principal objectivo desta parte é desenvolver os componentes que permitem ao utilizador configurar, consultar, visualizar e guardar o labirinto.

Esta área depende da estrutura disponibilizada pelo `MazeGenerator`, pelo que a comunicação entre os dois membros deverá ser definida antes da implementação final.

### Responsabilidades

**1. Leitura do ficheiro de configuração**

Estudar como ler e interpretar um ficheiro de texto com parâmetros no formato `KEY=VALUE`.

O programa deverá reconhecer as seguintes propriedades obrigatórias:

| Chave       | Descrição                 | Exemplo                |
| ----------- | ------------------------- | ---------------------- |
| WIDTH       | Largura do labirinto      | `WIDTH=20`             |
| HEIGHT      | Altura do labirinto       | `HEIGHT=15`            |
| ENTRY       | Coordenadas da entrada    | `ENTRY=0,0`            |
| EXIT        | Coordenadas da saída      | `EXIT=19,14`           |
| OUTPUT_FILE | Nome do ficheiro de saída | `OUTPUT_FILE=maze.txt` |
| PERFECT     | Tipo de geração           | `PERFECT=True`         |

Também deverá:

- Ignorar linhas que começam com `#`.
- Identificar parâmetros em falta.
- Identificar valores inválidos.
- Verificar se as coordenadas estão dentro dos limites.
- Verificar se entrada e saída são diferentes.
- Apresentar mensagens de erro compreensíveis.

**2. Validação da configuração**

Estudar como validar os valores recebidos antes de iniciar a geração.

Exemplos de situações que devem ser tratadas:

- Largura ou altura inválida.
- Coordenadas fora dos limites.
- Entrada igual à saída.
- Ficheiro inexistente.
- Formato incorrecto.
- Valores booleanos inválidos.
- Parâmetros obrigatórios em falta.

**3. Algoritmo de caminho mais curto**

Implementar um algoritmo que encontre um percurso válido entre a entrada e a saída.

Estudar principalmente:

- Breadth-First Search (BFS).
- Filas FIFO.
- Matrizes e grafos.
- Nós e vizinhos.
- Células visitadas.
- Predecessores.
- Reconstrução de caminhos.
- Conversão de movimentos em `N`, `E`, `S` e `W`.

O algoritmo deverá devolver o caminho mais curto, respeitando as paredes existentes no labirinto.

**4. Exportação para ficheiro**

Implementar a conversão da estrutura interna para o formato hexadecimal exigido pelo subject.

Cada célula será representada por um único dígito hexadecimal.

Os bits representam as paredes:

| Bit     | Direcção |
| ------- | -------- |
| 0 (LSB) | Norte    |
| 1       | Este     |
| 2       | Sul      |
| 3       | Oeste    |

Uma parede fechada corresponde a `1`; uma passagem aberta corresponde a `0`.

O ficheiro deverá conter:

1. A representação hexadecimal das células, linha por linha.
2. Uma linha vazia.
3. As coordenadas da entrada.
4. As coordenadas da saída.
5. O caminho mais curto, utilizando `N`, `E`, `S` e `W`.

Todas as linhas deverão terminar com `\n`.

**5. Representação visual**

Implementar a visualização do labirinto.

Existem duas opções permitidas:

- Representação ASCII no terminal.
- Representação gráfica com MiniLibX.

A escolha deverá ser discutida pelos dois membros antes de começar esta fase.

A representação deverá mostrar claramente:

- Paredes.
- Entrada.
- Saída.
- Caminho mais curto.
- Padrão visual `42`.

**6. Interacções com o utilizador**

O programa deverá permitir, enquanto está a ser executado:

- Gerar um novo labirinto.
- Mostrar o caminho mais curto.
- Esconder o caminho mais curto.
- Alterar as cores das paredes.

A apresentação do padrão `42` com cores específicas é opcional.

---

# 3. O que o isamagal deverá estudar

Esta secção funciona como um pequeno plano de estudo para preparar o desenvolvimento da sua parte.

Não é necessário começar imediatamente a programar. Primeiro, é importante compreender os conceitos que serão utilizados.

## 3.1. Python — fundamentos necessários

Rever os seguintes conteúdos:

| Conceito          | O que deve compreender                        |
| ----------------- | --------------------------------------------- |
| Variáveis e tipos | `int`, `str`, `bool`, `list`, `dict`, `tuple` |
| Condições         | `if`, `elif`, `else`                          |
| Ciclos            | `for` e `while`                               |
| Funções           | Parâmetros, retorno e organização             |
| Listas            | Criação, acesso, alteração e iteração         |
| Dicionários       | Chaves, valores e organização de dados        |
| Tuplos            | Representação de coordenadas                  |
| Excepções         | `try`, `except`, `raise`                      |
| Ficheiros         | Leitura e escrita                             |
| Módulos           | `import`, `from` e organização de ficheiros   |
| Type hints        | Anotações de tipos                            |
| Docstrings        | Documentação de funções e classes             |

## 3.2. Leitura e tratamento de ficheiros

Estudar:

- `open()`.
- `with open()`.
- Modos de abertura `r`, `w` e `a`.
- `read()`.
- `readline()`.
- `readlines()`.
- `split()`.
- `strip()`.
- `splitlines()`.
- Escrita em ficheiros.
- Tratamento de `FileNotFoundError` e `OSError`.

Objectivo: conseguir ler o ficheiro de configuração e guardar o resultado do labirinto sem erros inesperados.

## 3.3. Algoritmos e estruturas de dados

Esta é uma das partes mais importantes.

### A. Grafos

Um labirinto pode ser interpretado como um grafo.

- Cada célula representa um nó.
- As passagens entre células representam ligações.
- As paredes impedem determinadas ligações.
- A entrada e a saída representam os pontos de partida e chegada.

É importante perceber esta relação porque será utilizada na procura do caminho.

### B. Breadth-First Search (BFS)

Estudar o funcionamento do BFS.

Compreender:

- Como funciona uma fila FIFO.
- Como seleccionar o próximo nó.
- Como identificar os vizinhos.
- Como evitar visitar a mesma célula várias vezes.
- Como guardar o predecessor de cada célula.
- Como reconstruir o caminho final.

O BFS é adequado para encontrar o caminho mais curto num labirinto em que cada movimento tem o mesmo custo.

### C. Coordenadas

Compreender como trabalhar com coordenadas `(x, y)`.

É necessário saber:

- Como representar uma posição.
- Como verificar os limites da matriz.
- Como encontrar as células vizinhas.
- Como converter uma direcção num deslocamento.
- Como relacionar coordenadas com linhas e colunas.

## 3.4. Representação hexadecimal

Estudar:

- Sistema binário.
- Sistema decimal.
- Sistema hexadecimal.
- Operadores bitwise.
- Bit shifting.
- Bitwise OR (`|`).
- Bitwise AND (`&`).
- Conversão de números para hexadecimal.

O objectivo é compreender como quatro bits podem representar o estado das quatro paredes de uma célula.

Não basta converter um número para hexadecimal: é necessário compreender primeiro como construir correctamente os quatro bits.

## 3.5. Visualização no terminal

Se a equipa escolher ASCII, estudar:

- Impressão de matrizes.
- Caracteres para representar paredes.
- Caracteres para entrada e saída.
- Representação do caminho.
- Cores ANSI no terminal.
- Limpeza e actualização do terminal.

Se a equipa escolher MiniLibX, será necessário estudar adicionalmente:

- Inicialização da janela.
- Eventos de teclado.
- Desenho de pixels e rectângulos.
- Cores RGB.
- Ciclo de eventos.
- Gestão de janelas e recursos.

---

# 4. Arquitectura prevista do projecto

A arquitectura abaixo é uma proposta inicial para organizar o trabalho.

A estrutura definitiva poderá ser ajustada durante o desenvolvimento, desde que todos os requisitos obrigatórios sejam cumpridos.

```text
A-Maze-ing/
│
├── a_maze_ing.py
├── config.txt
├── README.md
├── LICENSE.md
├── Makefile
│
├── config/
│   ├── __init__.py
│   └── parser.py
│
├── maze_generator/
│   ├── __init__.py
│   └── generator.py
│
├── algorithms/
│   ├── __init__.py
│   └── pathfinding.py
│
├── visualization/
│   ├── __init__.py
│   └── display.py
│
├── output/
│   └── maze.txt
│
└── mazegen-1.0.0-py3-none-any.whl
```

### Responsabilidade de cada módulo

| Ficheiro                      | Responsabilidade                           | Responsável principal |
| ----------------------------- | ------------------------------------------ | --------------------- |
| `a_maze_ing.py`               | Ponto de entrada e coordenação do programa | Ambos                 |
| `config/parser.py`            | Leitura e validação da configuração        | isamagal              |
| `maze_generator/generator.py` | Geração do labirinto                       | lufranci              |
| `algorithms/pathfinding.py`   | Procura do caminho mais curto              | isamagal              |
| `visualization/display.py`    | Apresentação e interacções                 | isamagal              |
| `output/maze.txt`             | Ficheiro gerado pelo programa              | isamagal              |
| `README.md`                   | Documentação do projecto                   | Ambos                 |
| `LICENSE.md`                  | Licença de reutilização                    | Ambos                 |
| `Makefile`                    | Automatização de tarefas                   | Ambos                 |

**Nota importante sobre o pacote reutilizável:**

O subject exige que a classe `MazeGenerator` seja disponibilizada num módulo reutilizável, acompanhado da documentação e dos elementos necessários para construir um pacote instalável por `pip`.

A estrutura acima é uma organização de desenvolvimento. A equipa deverá preparar também os ficheiros de configuração de empacotamento, como `pyproject.toml`, e gerar o pacote `mazegen-*` na raiz do repositório.

---

# 5. Como os módulos vão comunicar

É importante que os dois membros não desenvolvam os seus componentes com formatos de dados diferentes.

Por isso, antes de implementar as funcionalidades, deverá ser definido um contrato de comunicação.

### Fluxo geral

```text
              config.txt
                  |
                  v
          config/parser.py
                  |
                  v
             a_maze_ing.py
                  |
                  v
       maze_generator/generator.py
                  |
                  v
          Estrutura do labirinto
                  |
          +-------+-------+
          |               |
          v               v
 algorithms/         visualization/
 pathfinding.py      display.py
          |
          v
     Caminho mais curto
          |
          v
    Exportação hexadecimal
          |
          v
       maze.txt
```

### Informação que deverá ser partilhada

O módulo de geração deverá disponibilizar, pelo menos:

- Largura e altura.
- Estrutura do labirinto.
- Estado das paredes de cada célula.
- Coordenadas da entrada.
- Coordenadas da saída.
- Acesso a uma solução válida.

O módulo de processamento deverá conseguir consultar esses dados sem precisar de conhecer os detalhes internos do algoritmo de geração.

### Interface a definir em conjunto

Antes de começar a integração, os dois membros deverão acordar:

1. Como será representada uma célula.
2. Como serão representadas as paredes.
3. Como serão guardadas as coordenadas.
4. Como o gerador disponibilizará a matriz.
5. Como o algoritmo de caminho receberá os dados.
6. Como será devolvido o caminho.
7. Como serão comunicados os erros.

Não se deve assumir que os módulos estão integrados apenas porque funcionam individualmente.

---

# 6. Plano de desenvolvimento

A equipa deverá seguir uma sequência de trabalho para evitar desenvolver funcionalidades dependentes de componentes que ainda não existem.

| Fase | Trabalho                                    | Responsáveis                                      |
| ---- | ------------------------------------------- | ------------------------------------------------- |
| 1    | Estudar o subject e discutir a arquitectura | Ambos                                             |
| 2    | Definir a estrutura de dados e interfaces   | Ambos                                             |
| 3    | Implementar o gerador                       | lufranci                                          |
| 4    | Implementar parser e validação              | isamagal                                          |
| 5    | Implementar o algoritmo BFS                 | isamagal                                          |
| 6    | Implementar os dois modos de geração        | lufranci                                          |
| 7    | Implementar exportação hexadecimal          | isamagal                                          |
| 8    | Implementar visualização e interacções      | isamagal                                          |
| 9    | Integrar os componentes                     | Ambos                                             |
| 10   | Testar e corrigir problemas                 | Ambos                                             |
| 11   | Preparar o pacote reutilizável              | Ambos, com responsabilidade principal de lufranci |
| 12   | Finalizar documentação e defesa             | Ambos                                             |

---

# 7. Git e organização do desenvolvimento

Para evitar conflitos e perda de trabalho, cada membro deverá trabalhar nas suas próprias branches.

### Branch principal

```text
main
```

Contém apenas versões integradas e testadas.

### Branches de desenvolvimento

```text
main
│
├── feature/maze-generator
│
├── feature/config-parser
│
├── feature/pathfinding
│
├── feature/visualization
│
└── feature/output-export
```

### Convenção de commits

Os commits devem descrever claramente o trabalho realizado.

Exemplos:

```bash
git commit -m "Add configuration parser"
git commit -m "Implement maze generation"
git commit -m "Add BFS pathfinding algorithm"
git commit -m "Implement hexadecimal export"
git commit -m "Add terminal maze visualization"
```

### Regras de colaboração

- Não desenvolver directamente na `main`.
- Cada membro deve testar a sua funcionalidade antes de abrir um Pull Request.
- Não modificar a interface partilhada sem comunicar ao outro membro.
- Não integrar código sem o compreender.
- Rever os Pull Requests antes de os aceitar.
- Manter os commits pequenos e organizados.

---

# 8. Requisitos técnicos e qualidade do código

Todo o código deverá respeitar as regras do subject.

### Python

- Python 3.10 ou superior.
- Type hints nas funções e variáveis aplicáveis.
- Docstrings seguindo PEP 257.
- Tratamento adequado de excepções.
- Utilização de context managers para gerir ficheiros.
- Código compatível com flake8.
- Código sem erros de mypy.

### Makefile

O projecto deverá possuir um Makefile com as seguintes regras:

| Regra     | Objectivo                                |
| --------- | ---------------------------------------- |
| `install` | Instalar as dependências necessárias     |
| `run`     | Executar o programa principal            |
| `debug`   | Executar o programa em modo de depuração |
| `clean`   | Remover ficheiros temporários e caches   |

---

# 9. Testes que deverão ser realizados

Não basta conseguir gerar um labirinto. É necessário verificar se ele respeita os requisitos.

### Testes de configuração

- Ficheiro inexistente.
- Configuração incompleta.
- Coordenadas inválidas.
- Entrada igual à saída.
- Dimensões inválidas.
- Valores de PERFECT inválidos.

### Testes de geração

- Labirinto pequeno.
- Labirinto grande.
- Seed igual em execuções diferentes.
- `PERFECT=True`.
- `PERFECT=False`.
- Paredes coerentes entre células vizinhas.
- Conectividade total.
- Existência do padrão `42`, quando as dimensões permitem.

### Testes de caminho

- Caminho válido entre entrada e saída.
- Caminho mais curto.
- Entrada e saída em posições diferentes.
- Caminho sem atravessar paredes.
- Reconstrução correcta das direcções.

### Testes de exportação

- Uma célula corresponde a um dígito hexadecimal.
- As paredes são correctamente codificadas.
- As linhas respeitam o formato.
- A entrada e saída são exportadas.
- O caminho é exportado com as direcções correctas.

### Testes de visualização

- Paredes visíveis.
- Entrada e saída identificáveis.
- Caminho visível e ocultável.
- Regeneração funcional.
- Alteração das cores funcional.

---

# 10. Documentação e aprendizagem

Cada membro deverá estudar a sua área, mas também compreender a parte do outro.

A divisão de tarefas não significa que cada pessoa só precisa de conhecer o seu próprio código.

Na avaliação, ambos deverão conseguir explicar:

- Como o programa funciona.
- Como os módulos comunicam.
- Como o labirinto é representado.
- Como o algoritmo de geração funciona.
- Como se encontra o caminho mais curto.
- Como funciona a representação hexadecimal.
- Como são tratados os erros.
- Como o módulo reutilizável pode ser instalado e utilizado.

O objectivo não é apenas terminar o projecto, mas compreender as decisões técnicas tomadas durante o desenvolvimento.

---

# 11. Recursos de estudo

Os seguintes temas devem ser pesquisados e estudados durante o projecto:

### Algoritmos

- Depth-First Search (DFS).
- Breadth-First Search (BFS).
- Backtracking.
- Randomized Prim's Algorithm.
- Randomized Kruskal's Algorithm.
- Graph traversal.
- Shortest path algorithms.

### Python

- Python Data Structures.
- Python File I/O.
- Python Exceptions.
- Python Modules and Packages.
- Python Type Hints.
- Python `collections.deque`.
- Python `random` module.

### Representação de dados

- Binary numbers.
- Hexadecimal numbers.
- Bitwise operators.
- Matrices and coordinates.
- Graph representation.

### Ferramentas

- Git e GitHub.
- flake8.
- mypy.
- pytest.
- Python virtual environments.
- Python package building.

Os recursos concretos consultados deverão ser acrescentados à documentação final do projecto.

---

# 12. Objectivo final

No final, teremos um programa capaz de:

1. Receber uma configuração.
2. Validar os parâmetros.
3. Gerar um labirinto aleatório.
4. Garantir a validade da estrutura.
5. Encontrar o caminho mais curto.
6. Exportar o resultado em hexadecimal.
7. Apresentar o labirinto visualmente.
8. Permitir interacções com o utilizador.
9. Disponibilizar um módulo de geração reutilizável.

**A-Maze-ing — Two developers, one maze, one solution.**

