* **Visão Geral**
* Página 1: Arquitetura do Ecossistema (Frontend, Wasm e Compilador)
* Página 2: Guia da Linguagem meuPiá (Cheat Sheet)
* Página 3: O Motor Visual (GridManager e Timeline de Execução)


* **meuPia-core (O Compilador)**
* Página 4: Pipeline de Compilação (Lexer, Parser, AST e Code Gen)
* Página 5: Tipagem Estática e Concatenação Mágica (`_S`)
* Página 6: Sistema de Plugins Dinâmicos (`usar`)


* **meuPia-lab (O Ambiente Web)**
* Página 7: Integração Pyodide e Execução Assíncrona
* Página 8: Editor de Código (CodeMirror) e Terminal (Xterm.js)
* Página 9: Estrutura de Missões JSON (Código, Testes e Mapas)



---

## Página 1 - Visão Geral da Arquitetura

O ecossistema **meuPiá** é dividido em dois repositórios principais que trabalham em conjunto para entregar uma experiência de programação fluida e instantânea no navegador, sem a necessidade de servidores de backend para a execução do código do aluno.

### A Divisão de Responsabilidades

1. **meuPia-lab (Frontend):** A interface do usuário construída com Vanilla JS e Vite. Contém o editor de código (CodeMirror), o terminal emulado (Xterm.js) e o motor de renderização visual dos algoritmos.
2. **meuPia-core (Compilador):** O coração da linguagem, escrito em Python. Ele recebe o código em Portugol, passa por um pipeline rigoroso (Análise Léxica, Sintática e Semântica) e gera código Python válido equivalente.

### O Fluxo de Execução Assíncrona via WebAssembly

A mágica de rodar o compilador Python nativamente no navegador acontece graças ao **Pyodide**, um porte do CPython para WebAssembly (Wasm). O fluxo de comunicação entre o Javascript (Frontend) e o Python (Core) funciona da seguinte forma:

1. **Interação do Usuário:** O aluno digita o código em Portugol no CodeMirror e clica em "Executar".
2. **Interceptação e Ponte (Wasm):** O `meuPia-lab` captura esse texto e o envia assincronamente para o ambiente Pyodide instanciado no navegador.
3. **Compilação (meuPia-core):** Dentro do Pyodide, o `meuPia-core` assume o controle. O analisador léxico tokeniza a entrada, o sintático valida as regras da linguagem e o semântico verifica a consistência dos tipos (ex: garantindo que uma `filaPrioridade` ou um `dicionario` estão sendo usados corretamente).
4. **Geração e Execução:** O código é convertido para Python. Funcionalidades exclusivas, como a concatenação de strings e inteiros, são resolvidas por classes customizadas (`_S`) para imitar a flexibilidade do Javascript. O código final é então executado via `exec()`.
5. **Gerenciamento Dinâmico de Pacotes:** Se o código utilizar a diretiva `usar "nome_do_plugin"`, o Pyodide utiliza o `micropip` para buscar e baixar os arquivos `.whl` necessários dinamicamente via CDN (GitHub ou jsDelivr), injetando as dependências em tempo de execução.

### Sincronizando Código e Visualização (GridManager)

Como o código Python roda em sua própria thread Wasm, a atualização da interface visual do lab requer uma abordagem de Linha do Tempo (Timeline). Durante a execução via `exec()`, o Python não manipula o DOM diretamente; em vez disso, ele dispara comandos de ação (como `grid_visitar`).

O `meuPia-lab` enfileira esses comandos em um `GridState` (array de frames). O `GridRenderer` do Javascript então itera sobre esses frames, permitindo que o aluno pause, avance ou retroceda a visualização do algoritmo passo a passo, separando perfeitamente a lógica de execução da lógica de renderização.

---

## Página 2 - Guia da Linguagem (Cheat Sheet)

A linguagem meuPiá utiliza o Portugol como base, adicionando recursos modernos de Orientação a Objetos e estruturas de dados avançadas para o ensino de Inteligência Artificial.

### Variáveis e Tipagem

O meuPiá exige a declaração do tipo da variável para promover boas práticas, embora a tipagem seja gerenciada de forma inteligente e convertida para o dinamismo do Python durante a compilação.

Graças à funcionalidade de concatenação mágica, você pode concatenar textos e números diretamente sem precisar de funções de conversão.

```text
inteiro idade = 25
string nome = "Henry"

escreva("Olá, meu nome é " + nome + " e tenho " + idade + " anos.")

```

### Estruturas de Dados Nativas

O compilador traz estruturas nativas poderosas que são mapeadas diretamente para as bibliotecas otimizadas do Python por debaixo dos panos.

```text
// Dicionários (Tabelas Hash)
dicionario aluno = {}
aluno["nome"] = "Alice"
aluno["nota"] = 10

// Fila de Prioridade (Heap)
filaPrioridade fila = novo filaPrioridade()

```

### Laços de Repetição (Loops)

A sintaxe de repetição é expressiva e desenhada para facilitar o entendimento de iterações em algoritmos de busca e ordenação.

```text
para i de 1 ate 10 faca
    escreva("Contador: " + i)
fimPara

```

### Funções e Métodos

A declaração de comportamentos é feita através da palavra-chave `metodo`.

```text
metodo calcularArea(inteiro base, inteiro altura)
    inteiro area = (base * altura) / 2
    retorna area
fimMetodo

```

### Orientação a Objetos Completa

O meuPiá suporta o paradigma de Orientação a Objetos de forma nativa, permitindo instanciamento através da palavra-chave `novo`.

```text
classe Robo
    string nome
    inteiro bateria

    metodo construtor(string n)
        nome = n
        bateria = 100
    fimMetodo

    metodo andar(inteiro passos)
        bateria = bateria - passos
        escreva(nome + " andou " + passos + " passos.")
    fimMetodo
fimClasse

// Instanciando a classe
Robo explorador = novo Robo("Curiosity")
explorador.andar(10)

```

