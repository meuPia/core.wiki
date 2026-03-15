# Escrevendo Código no meuPia-core

Bem-vindo à documentação oficial da sintaxe do **meuPiá**. Este guia detalha como estruturar e escrever algoritmos utilizando o nosso compilador `meuPia-core`.

A linguagem foi desenhada para ser expressiva, combinando a didática clássica do Portugol com recursos avançados de programação moderna, permitindo desde a criação de lógicas simples até a estruturação de agentes de Inteligência Artificial e sistemas embarcados.

---

## 1. Estrutura Básica de um Algoritmo

Todo código no meuPiá segue uma estrutura estrita baseada em blocos, validada pelo nosso analisador sintático. A declaração começa com a palavra-chave `algoritmo` seguida pelo nome do programa em formato de string.

A estrutura fundamental exige um bloco de declaração (como `var`, `classe` ou `funcao` - todos opcionais), seguido obrigatoriamente pela palavra `inicio`, os comandos a serem executados, e finalizado com `fim_algoritmo`.

```text
algoritmo "MeuPrimeiroCodigo"

inicio
    escreva("Olá, mundo!")
fim_algoritmo

```

## 2. Variáveis e Tipos de Dados

A declaração de variáveis ocorre antes do bloco `inicio`, dentro do bloco delimitado pela palavra-chave `var`. O meuPiá suporta múltiplas variáveis do mesmo tipo na mesma linha, separadas por vírgula.

Os tipos nativos suportados e convertidos pelo `code_generator.py` incluem:

* `inteiro`: Para números inteiros.
* `real` ou `float`: Para números de ponto flutuante.
* `string` ou `cadeia`: Para textos.
* `dicionario`: Estrutura de chave-valor (traduzido para o `{}` do Python).
* `filaprioridade`: Uma fila baseada em *heap* (traduzido usando `heapq` do Python).

```text
algoritmo "CalculoJedi"

var
    nomePadawan, mestre : string
    nivelForca : inteiro
    afinidadeLuminosa : real
    mochila : dicionario
    tarefas : filaprioridade

inicio
    nomePadawan = "Luke"
    nivelForca = 8500
    
    // O meuPiá possui "Concatenação Mágica" nativa
    // Você pode somar strings e inteiros diretamente sem erro!
    escreva("O nível de força do " + nomePadawan + " é " + nivelForca)
fim_algoritmo

```

> **Nota Técnica:** Por debaixo dos panos, o gerador de código Python utiliza uma classe *wrapper* customizada chamada `_S` para permitir a concatenação mágica de tipos diferentes com strings, garantindo que operações como `"Texto " + 10` funcionem perfeitamente.

## 3. Estruturas de Dados e Funções Embutidas

O compilador traduz automaticamente diversos métodos nativos do Portugol para as funções equivalentes e otimizadas em Python.

Para manipulação de listas e arrays (utilizando colchetes `[]` e comandos de identificador), você pode encadear as seguintes chamadas:

* `.tamanho` (traduzido para `len`)
* `.adicionar(item)` (traduzido para `append`)
* `.pegar(chave)` (traduzido para `get`)
* `.atualizar(chave)` (traduzido para `update`)
* `.limpar()` (traduzido para `clear`)

Matemática avançada também está embutida na linguagem, bastando chamar os métodos (ex: `raiz`, `potencia`, `seno`, `cosseno`, `teto`, `piso`, `pi`, `absoluto`) que são mapeados diretamente para a biblioteca `math` do Python.

## 4. Estruturas de Controle (Condicionais e Laços)

### Condicional `se` / `então` / `senão`

O bloco condicional avalia expressões lógicas usando os operadores nativos (`=`, `<>`, `<`, `>`, `<=`, `>=`, `e`, `ou`, `nao`).

```text
algoritmo "ControleDeAcesso"

inicio
    se (nivelForca > 9000) entao
        escreva("É mais de 9000!")
    senao
        escreva("Ainda precisa de treinamento.")
    fim_se
fim_algoritmo

```

### Laço `para`

Ideal para iterações controladas. A sintaxe aceita a definição opcional de um `passo`.

```text
algoritmo "AfinarGuitarra"

var
    corda : inteiro

inicio
    // Iterando pelas 6 cordas de uma guitarra
    para corda de 1 ate 6 passo 1 faca
        escreva("Afinando a corda: " + corda)
    fim_para
fim_algoritmo

```

### Laço `enquanto`

Utilizado quando o número de iterações não é conhecido previamente. Você pode controlar o fluxo usando os comandos `continue` e `interrompa` (que traduz para `break`).

```text
algoritmo "BuscaEmLargura"

var
    buscando : inteiro

inicio
    buscando = 1
    enquanto buscando = 1 faca
        escreva("Analisando nó...")
        interrompa // Sai do laço imediatamente
    fim_enquanto
fim_algoritmo

```

## 5. Funções e Modularidade

Você pode criar funções personalizadas para reaproveitar lógica usando a palavra `funcao` e retornar valores com `retorne`. O escopo exige o fechamento com `fim_funcao`.

```text
algoritmo "Calculadora"

funcao somarSinais(inteiro a, inteiro b)
    retorne a + b
fim_funcao

inicio
    escreva(somarSinais(10, 5))
fim_algoritmo

```

## 6. Orientação a Objetos e Inteligência Artificial

Um dos grandes diferenciais do meuPiá é o suporte nativo à Orientação a Objetos, crucial para ensinar arquiteturas complexas. O analisador sintático processa declarações de `classe` e `metodo`.

O método especial `construtor` é mapeado perfeitamente para o `__init__` do Python, e o compilador injeta silenciosamente o parâmetro `self` por debaixo dos panos para manter a sintaxe limpa para o aluno. Instâncias são criadas com a palavra `novo`.

```text
algoritmo "SistemaAgentes"

classe AgenteBusca
    string nome
    
    metodo construtor(string n)
        nome = n
    fim_funcao
    
    metodo investigar(string ambiente)
        escreva(nome + " está investigando: " + ambiente)
    fim_funcao
fim_classe

inicio
    var inspetor : AgenteBusca
    inspetor = novo AgenteBusca("Agente Lang")
    inspetor.investigar("Rede Neural")
fim_algoritmo

```

## 7. Sistema de Plugins e MPGP

O ecossistema meuPiá é expansível. Utilizando a diretiva `usar "nome_do_plugin"` antes do bloco `var` ou `inicio`, o compilador gera automaticamente os *imports* necessários no Python.

Os plugins mapeados internamente pelo gerador de código incluem:

* `usar "ia"` (Módulo de Inteligência Artificial)
* `usar "maker"` (Módulo IoT/Embarcados)
* `usar "espacial"`
* `usar "testes"`
* `usar "grid"`

Se um pacote não estiver disponível localmente, ele pode ser instalado através do nosso próprio gerenciador de pacotes por linha de comando, o **MPGP** (meuPiá Gerenciador de Pacotes). Por exemplo, rodando `mpgp instale ia` no terminal, o gerenciador buscará o repositório correto no Github (`git+https://github.com/meuPia/ia.git`) e o instalará via `pip`.