- [Aula 01 - Apresentação](#aula-01---apresentação)
- [Aula 02 - Linguagem JavaScript. Introdução](#aula-02---linguagem-javascript-introdução)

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

- Objetos
  - Um **objeto** em JavaScript é um contentor de pares nome-valor!
  - **Objeto Literal**: `{ prop1: valor1, prop: valor2, …}`
  - **propriedades** são membros de um objeto que armazenam valores.
  - Uma propriedade que armazena uma função é um **método**
  - 2 sintaxes para acesso a propriedades:
    - *Dot notation*: - `obj.propName`
      - Apenas pode ser usada para acesso a propriedades com nomes que são identificadores válidos
    - *Subscript notation*
      - Aceder a uma **propriedade** com nome dado por uma expressão: `obj[e´xp]`
      - Pode ser usada para acesso a propriedades cujo nome não é um identificador válido
      - Chamar um método com nome dado por uma expressão: `obj[exp]()`
  - Introspeção sobre objetos em Javascript  (comparação com Reflexão via .Net ou Java):
    - Enumeração sobre nomes das propriedades  de um objeto – `for(var key in objRef)`

---
**Recursos**

- [Código da aula]()
- [Vídeo da aula](https://videoconf-colibri.zoom.us/rec/share/UJ0Bz7J_BtpdMY06kWkwaxJdqGOZin1-AYH9gPPi8gL1ZTiVZOC2Pa7AssXpl8hd.oXHDnYdlomPDn0z3)
- [Node.js](https://nodejs.org/)
- [V8 wiki](https://v8.dev/docs)
- [ECMA-262](https://www.ecma-international.org/publications/files/ECMA-ST/Ecma-262.pdf) - Especificação/norma da linguagem JavaScript (aka. ECMAScript)
- [npm](https://www.npmjs.com/)
- [nodeschool.io](https://nodeschool.io/)
- [TPC 01](TPC#tpc-01)

---