# Estrutura de Dados e Classes do Projeto

O aplicativo é totalmente orientado a objetos. Nenhuma informação do filme é escrita diretamente do código das telas (`hardcoded`). Todos os dados são carregados dinamicamente a partir de arquivos JSON e transformados em objetos e modelos da aplicação.

---

## Classes Principais

### Classe Filme

A classe `Filme` representa a obra principal do aplicativo.

**Principais atributos:**
- `id`
- `titulo`
- `tituloOriginal`
- `ano`
- `paisOrigem`
- `generos`
- `duracaoMinutos`
- `classificacao`
- `imagemPrincipal`
- `direcao`
- `roteiro`
- `producao`
- `producaoExecutiva`
- `musica`
- `estudios`
- `sinopseCurta`
- `enredo`

---

### Classe PessoaElenco

A classe `PessoaElenco` representa cada ator, atriz ou membro da equipe listado na tela de elenco.

**Principais atributos:**
- `nome`
- `personagem`
- `foto`
- `siteOficial`

> **Nota:** O atributo `siteOficial` pode ser `null`. Quando for `null`, o aplicativo não exibirá o botão ou atalho de link externo no card do ator.

---

### Classe MenuItemApp

A classe `MenuItemApp` representa cada botão do menu principal presente na Tela Inicial.

**Principais atributos:**
- `id`
- `titulo`
- `icone`
- `rota`

---

### Classe SecaoConteudo

A classe `SecaoConteudo` representa uma seção textual informativa na Tela de Detalhes, como as três regras dos Mogwai ou os detalhes de produção.

**Principais atributos:**
- `id`
- `titulo`
- `icone`
- `descricao`
- `itens`

---

### Classe Curiosidade

A classe `Curiosidade` representa cada grupo ou categoria de curiosidades exibido na Tela de Curiosidades.

**Principais atributos:**
- `id`
- `icone`
- `titulo`
- `itens`

---

### Classe LinkOficial e CategoriaLink (Nova)

As classes `LinkOficial` e `CategoriaLink` representam a estrutura de links externos agrupados na nova **Tela de Sites Oficiais**.

**Atributos de LinkOficial:**
- `rotulo`
- `url`

**Atributos de CategoriaLink:**
- `id`
- `titulo`
- `links` (Lista de objetos `LinkOficial`)

---

## Repository

O carregamento e mapeamento dos dados é centralizado na classe `FilmeRepository`.

**Métodos obrigatórios:**
- `carregarFilme()`
- `carregarElenco()`
- `carregarMenu()`
- `carregarCuriosidades()`
- `carregarSitesOficiais() `

Esses métodos leem os arquivos JSON correspondentes em `assets/data/`, realizam a conversão do conteúdo via `jsonDecode` e retornam instâncias das classes/modelos prontas para consumo das telas.

---

## Estrutura das Pastas de Assets

```text
assets/
  data/
    filme.json
    elenco.json
    prototipo.json
    curiosidades.json
    sites_oficiais.json
  images/
    filme/
    elenco/
    icones/
