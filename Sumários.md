- [Aula 01 - Apresentação](#aula-01---apresentação)
- [Aula 02 - Linguagem JavaScript. Introdução](#aula-02---linguagem-javascript-introdução)
- [Aula 03 - Linguagem JavaScript: tipos primitivos e objetos](#aula-03---linguagem-javascript-tipos-primitivos-e-objetos)
- [Aula 04 - Linguagem JavaScript. Funções](#aula-04---linguagem-javascript-funções)
- [Aula 05 - Linguagem JavaScript. Funções (continuação)](#aula-05---linguagem-javascript-funções-continuação)
- [Aula 06 - Node.js: Introdução](#aula-06---nodejs-introdução)

---

# Aula 01 - Apresentação

_08-10-2020 (15:30/17h00 - Zoom)_

**Sumário**

- Apresentação da disciplina de Programação na Internet -- PI
- Modo de funcionamento da UC
  - Aulas de 3ª e 6ª feira - Zoom
  - Aula de 5ª feira - presencial
    - 14:00 - Apenas um turno presencial (metade da turma em cada semana)
    - 15:30 - Remoto via Zoom em Breakout, para esclarecimento de dúvidas ou complemento das aulas práticas
- Aulas práticas e esclarecimento de dúvidas apenas remotos.
- Moodle
  - Informação institucional  
  - Divulgação de Mensagens
  - Publicação de notas
- Slack
  - [Workspace de PI](https://join.slack.com/t/isel-leic-pi-2020-1/shared_invite/zt-htt6i3o2-~Ia~7nPbzgHovVdi0dpnZw)
  - Channel da turma: [#li51d-lfalcao](https://isel-leic-pi-2020-1.slack.com/archives/C01BVC6FVB6)

- Regras de avaliação
- Bibliografia
- Documentação suplementar: [nodeschool.io](https://nodeschool.io/) e [github.com/maxogden/art-of-node](https://github.com/maxogden/art-of-node)

- Tecnologias (pela seguinte ordem):
  1. Javascript (75%)
  2. HTTP (20%)
  3. HTML e CSS (user interface) (5%)

- Aplicação Web = Servidor HTTP (2, pode 1) + Cliente Browser (3, 2, 1)
  E.g C# se ASP.net (em Pi 2002 - 2015) kotlin ou Java se Spring (em Daw)

---
**Recursos**

- [Video da aula - Zoom](https://videoconf-colibri.zoom.us/rec/share/8PcxNVhtt_u9RPkax6zW6Mdsr6Y8cFna76WcV6Dsjd6Xl3o8mughQdpfWpy5CbOI.KIbt1yAJGoZMRLu5)

---

# Aula 02 - Linguagem JavaScript. Introdução

_09-10-2020 (09:30/11h00 - Zoom)_

- V8 JavaScript Engine projeto open-source de uma máquina virtual da Google, parte integrante do Browser Chrome, lançado em 2008.
- **V8** como um **Ambiente Virtual de Execução** com as mesmas características de outros ambientes como JVM, ou CLR.
- Os componentes são distribuídos em código fonte JavaScript, podendo o JavaScript ter também uma perspetiva de linguagem intermédia como target de compiladores de linguagens como o Scala, Clojure, entre outras.
- O ambiente Node.js concilia a **máquina virtual V8 + modelo de distribuição e reutilização de componentes** -- **NPM** package manager

- Standard de uma linguagem de script. **ECMA – 262**

- Evolução histórica do Javascript desde o seu aparecimento em 1995 com o objetivo inicial de uma linguagem de scripting para o browser, até à versão EcmaScript 6

- Ambiente de desenvolvimento:
  - Editor e.g. Visual Code, Notepad++, InteliJ, etc.
  - Modo use strict
  - **ESLint** -- Javascript linter

- Análise das características da linguagem de programação Javascript como: dinâmica, funcional, untyped, e interpretada/compilada em tempo de execução.
- [Duck Typing](https://en.wikipedia.org/wiki/Duck_typing)
- Scopes:
  - `let` e `const` – variáveis que **NÃO** podem ser usadas fora do bloco em que foram declaradas. _Temporal Dead Zone_
  - `var` - scope da função onde é declarada. Recomendação de **NÃO** usar.
- Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
- Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- operador `typeof` e `instanceof`
- **template strings** -- suporte para _expression interpolation_ `=>` `${expression}`

---
**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-2021i-LEIC51D/commit/feb92ccc2db45e972bbb42a17b85136724b61237)
- [Vídeo da aula](https://videoconf-colibri.zoom.us/rec/share/UJ0Bz7J_BtpdMY06kWkwaxJdqGOZin1-AYH9gPPi8gL1ZTiVZOC2Pa7AssXpl8hd.oXHDnYdlomPDn0z3)
- [Node.js](https://nodejs.org/)
- [V8 wiki](https://v8.dev/docs)
- [ECMA-262](https://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf) - Especificação/norma da linguagem JavaScript (aka. ECMAScript)
- [npm](https://www.npmjs.com/)
- [nodeschool.io](https://nodeschool.io/)
- [TPC 01](TPC#tpc-01)

---

# Aula 03 - Linguagem JavaScript: tipos primitivos e objetos

_15-10-2020 (14:00/17h00 - E.1.08/Zoom)_

- Sistema de tipos EcmaScript edição 6: `Object` e **Primitivos** (todos os outros que não são `Object`)
- Tipos Primitivos: `Undefined`, `Null`, `Boolean`, `Number`, `String`.
- operador `typeof` e `instanceof`
- **template strings** -- suporte para _expression interpolation_ `=>` `${expression}`

- Objetos
  - Um **objeto** em JavaScript é um contentor de pares nome-valor!
  - **Objeto Literal**: `{ prop1: valor1, prop: valor2, …}`
  - **propriedades** são membros de um objeto que armazenam valores.
  - Uma propriedade que armazena uma função é um **método**
  - 2 sintaxes para acesso a propriedades:
    - *Dot notation*: - `obj.propName`
      - Apenas pode ser usada para acesso a propriedades com nomes que são identificadores válidos
    - *Subscript notation*
      - Aceder a uma **propriedade** com nome dado por uma expressão: `obj[exp]`
      - Pode ser usada para acesso a propriedades cujo nome não é um identificador válido
      - Chamar um método com nome dado por uma expressão: `obj[exp]()`
  - Introspeção sobre objetos em Javascript  (comparação com Reflexão via .Net ou Java):
    - Enumeração sobre nomes das propriedades  de um objeto – `for(var key in objRef)`

- _Arrays_
  - Arrays literais: [“elem1”, , “elem2”] -- a posição 1 fica com o elemento undefined
  - Crescem automaticamente, como List do Java ou .Net
  - Não são tipificados, logo são heterogéneos.
  - Os elementos são obtidos por uma chave numérica, ou em string, tal como para as outras propriedades
  - A principal diferença para os objetos é que têm uma propriedade `length` que é alterada automaticamente.

- Funções
  - As funções são declaradas como literais que criam um valor função. 3 formas:
    - função sem nome - definição de função - e.g. `function () {}` (função anónima)
    - função com nome - declaração de função - e.g. `function foo()` {}
    - _arrow function_ e.g. `() => {}` (função anónima)
  - Uma função tem uma propriedade `name` que guarda o nome declarado na função.
  - Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
  - O nome da variável que refere uma função != da propriedade name dessa função
  - O número de argumentos (parâmetros atuais), não tem que coincidir com o número de parâmetros formais.

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-2021i-LEIC51D/commit/5d762bafb488616d14d92fba7782e3d2ccecc5ba)
- [Vídeo da aula](https://videoconf-colibri.zoom.us/rec/share/R1T_6JNVCVLnaCocky6S3pTQoKbGUB7jZ5gFth8B-tlCHVFjK68I1woL4EhzngQD.v-hV4eRDMtI8Aevk)
- [Eloquent Java Script - Capítulo 3](https://eloquentjavascript.net/03_functions.html)
- [TPC 02](TPC#tpc-02)

---

# Aula 04 - Linguagem JavaScript. Funções

_16-10-2020 (09:30/11h00 - Zoom)_

- Funções
  - As funções são declaradas como literais que criam um valor função. 3 formas:
    - função sem nome - definição de função - e.g. `function () {}` (função anónima)
    - função com nome - declaração de função - e.g. `function foo()` {}
    - _arrow function_ e.g. `() => {}` (função anónima)
  - Uma função tem uma propriedade `name` que guarda o nome declarado na função.
  - Funções anónimas têm a propriedade `name` igual a _string_ vazia (`""`).
  - O nome da variável que refere uma função != da propriedade name dessa função
  - O número de argumentos (parâmetros atuais), não tem que coincidir com o número de parâmetros formais.

  - Invocação de funções
    - *Scope* (visibilidade) de uma função e de um bloco.
    - *Closure* de uma função:
      - Criado um novo por cada invocação da função
      - Pode ter um tempo de vida superior à execução dessa chamada à função, se ficarem acessíveis internas funções criadas nessa chamada

    - Todas as funções recebem dois parâmetros implícitos: `this` e `arguments`
    - `arguments` é uma coleção com o mesmo comportamento de _array_ mas sem os seus métodos
    - `this` é o objeto corrente na chamada à função. Este objeto depende da forma com o a função é chamada.

  - 4 formas de chamar uma função:
    1. Como uma função -- this igual ao objeto global ou `undefined` (se em modo `strict`)
    2. Como um método -- this igual ao target e.g. `target.methodName()`
    3. Como construtor -- this igual ao objeto criado e.g. `new funcName()`
    4. Através dos métodos `function.apply()` ou `function.call()`

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-2021i-LEIC51D/commit/190459237a8d56071a67e30ba67138df76619a63)
- [Vídeo da aula](https://videoconf-colibri.zoom.us/rec/share/n_r9_-Mi2DK756ZF6GlQTJonC3BjrdJIGNnFaSZ_6_RA6fLUjBM-IjuJTVtf0Whv.cOzRj_pTeFeKqXyI)
- [Data Structures: Chapter 4: Objects and Arrays](https://eloquentjavascript.net/04_data.html)
- [strict mode](http://devdocs.io/javascript/strict_mode)
- [TPC 02](TPC#tpc-02)

---

# Aula 05 - Linguagem JavaScript. Funções (continuação)

_22-10-2020 (14:00/17h00 - E.1.08/Zoom)_

- Função Construtora - Chamada realizada com o operador prefixo `new`
  - O operador `new` altera o significado do `this` que refere o objeto criado;
  - O construtor retorna implicitamente o novo objeto (`this`) a não ser que haja retorno explícito;
  - Função Construtora --- tem uma propriedade explícita `prototype`;
  - Utilização de `Function::call()` para chamar um construtor "base"
  - Modo `strict`

- _Prototypes_
  - Objeto ––– `constructor` –––> função Construtora (código) ––– `prototype` –––> objeto Protótipo.
  - O protótipo tem a semântica do padrão de desenho Prototype
  - O protótipo serve de “modelo” à criação de novos objetos
  - Cada objeto tem uma propriedade implícita que refere o seu protótipo.
  - Exemplos de atualização do `prototype` e reflexo nos objetos com esse `prototype`
  - __proto__ -- !!!!Não standard!!!!!!
  - `Object.create(prototipo)` -- cria um novo objeto cujo protótipo é o parâmetro recebido

- _Properties Lookup_ (**o objeto tem precedência sobre o protótipo**)
  - Primeiro procura no objeto uma propriedade com o nome igual
  - Caso não encontre, então procura no prototype uma propriedade com esse nome prototype chain
  - Sobreposição de propriedades e comportamento do _prototype chain_
  - Acesso ao protótipo de um objeto: `obj.constructor.prototype` ou `Object.getPrototypeOf(obj)`

- A maioria das funções par manipulação de _arrays_ estão no seu prototype. Exemplos de utilização: `filter`, `foreach`, `push`, `pop`, `map`

- É possível acrescentar ou alterar comportamento a um "tipo" através do seu *prototype*.

- Nas _arrow functions_ comportamento relativo ao `this` altera-se: **o `this` de uma _arrow function_ é sempre o `this` que existia no momento da definição**. Sendo assim o `this` não muda dependendo da forma como a função é chamada

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-2021i-LEIC51D/commit/d8c11f954a0da480d6f852b28a37d5ff3d37ae59)
- [Vídeo da aula](https://videoconf-colibri.zoom.us/rec/share/l42DgmkrHBIf8o_JzzY3PJ7aAkTl8En3MEYpKd6dnFMvrx2Lul3xhrHrWhV875oD.gZQR2I1eu248n46q)
- [Eloquent Java Script - Capítulo 6](https://eloquentjavascript.net/06_object.html) - *Methods and prototypes*
- [TPC 03](TPC#tpc-03)

---

# Aula 06 - Node.js: Introdução

_23-10-2020 (09:30/12h00 - Zoom)_

- Node.js:  Google's **V8 JavaScript engine** + **event loop** + **low-level I/O API**;
- **Event Loop** para executar **operações** (na forma de **callbacks**) quando um **evento** ocorre.
- _Felix Geisendörfer_: “everything runs in parallel except your code.”
- Vários **callbacks** podem responder a um mesmo evento, **mas só um** é executado em cada instante – **sequencialmente**.
- Os **callbacks NÃO são interrompidos por outros callbacks**, nem correm em paralelo com outros callbacks.
- Do ponto de vista da linguagem JavaScript o Node.js oferece um ambiente _single-threaded_.
- Todas as operações de I/O do Node.js podem ser executadas em paralelo e.g. ler ficheiros; pedidos HTTP,….
- As operações de I/O usam técnicas **non-blocking**.

---

Distinção entre os modelos:

- single-threaded com IO bloqueante
- _multi-threaded_
- single-threaded com IO não-bloqueante assíncrono - Node.js

Distinção entre modelo de chamada **síncrono** versus **assíncrono**.

- Esquematização num diagrama de sequência que evidencia a diferença entre o modelo de chamada síncrono vs assíncrono.
- Exemplo de bloqueio da thread principal Node.js
  
---

- Módulos em Node.js
  - `require(‘nome’)` -- incorpora um módulo Node na forma de um objecto.
  - **módulo** -- biblioteca Javascript que disponibiliza funcionalidades.
  - `fs = require('fs')` -- módulo _file system_

---

**Recursos**

- [Código da aula](https://github.com/isel-leic-pi/PI-2021i-LEIC51D/commit/14d8a9b0ac177bf1bd02926b446cc587b943786b)
- [Vídeo da aula](https://videoconf-colibri.zoom.us/rec/share/yvD_PAE7ZRVTe1I8zYf-L20Kg5JM06HFQNK3bLPZ3rlotWd4PiqagiR07K99vEsq.dhXOlZLc1WRSUQhj)
- [Node.js 8 the right way (2nd Edition)](https://pragprog.com/book/jwnode2/node-js-8-the-right-way)
  - Capítulo 1 - How Node.js Applications Work
  - Capítulo 2
    - Programming for the Node.js Event Loop
    - Reading and Writing Files Asynchronously
- [Node.js documentation](https://nodejs.org/en/docs/)
- [Módulo `fs`](https://nodejs.org/dist/latest-v11.x/docs/api/fs.html)

---