O aplicativo deve ser orientado a objetos. Por isso, as informações do filme não serão escritas diretamente nas telas. Elas serão carregadas de arquivos JSON e transformadas em objetos.

## Classes principais

## Classe Filme

A classe `Filme` representa a obra principal do aplicativo.

Principais atributos:

- `id`
- `titulo`
- `tituloOriginal`
- `ano`
- `paisOrigem`
- `generos`
- `duracaoMinutos`
- `classificacao`
- `direcao`
- `roteiro`
- `producao`
- `producaoExecutiva`
- `musica`
- `estudios`
- `sinopseCurta`
- `enredo`
- `linksOficiais`

## Classe PessoaElenco

A classe `PessoaElenco` representa cada ator ou atriz presente na tela de elenco.

Principais atributos:

- `nome`
- `personagem`
- `foto`
- `siteOficial`

O atributo `siteOficial` pode ser `null`. Quando for `null`, o aplicativo não deve mostrar botão de link externo.

## Classe MenuItemApp

A classe `MenuItemApp` representa cada botão da tela inicial.

Principais atributos:

- `id`
- `titulo`
- `icone`
- `rota`

## Classe SecaoConteudo

A classe `SecaoConteudo` representa uma seção textual, como regras dos Mogwai ou detalhes de produção.

Principais atributos:

- `id`
- `titulo`
- `icone`
- `descricao`
- `itens`

## Classe Curiosidade

A classe `Curiosidade` representa cada grupo de curiosidades mostrado na tela de curiosidades.

Principais atributos:

- `id`
- `icone`
- `titulo`
- `itens`

## Repository

O carregamento dos dados será centralizado na classe `FilmeRepository`.

Métodos sugeridos:

- `carregarFilme()`
- `carregarElenco()`
- `carregarMenu()`
- `carregarCuriosidades()`

Esses métodos devem ler os arquivos JSON, converter o conteúdo com `jsonDecode` e retornar objetos prontos para as telas.

## Estrutura das pastas

```text
assets/
  data/
    filme.json
    elenco.json
    prototipo.json
    curiosidades.json
  images/
    filme/
    elenco/
    icones/
```

## Arquivo filme.json

O arquivo `filme.json` guarda os dados principais do filme.

```json
{
  "filme": {
    "id": "gremlins-1984",
    "titulo": "Gremlins",
    "tituloOriginal": "Gremlins",
    "ano": 1984,
    "paisOrigem": "Estados Unidos",
    "generos": ["Comédia", "Terror", "Fantasia", "Natalino"],
    "duracaoMinutos": 106,
    "classificacao": "PG",
    "imagemPrincipal": "assets/images/filme/gizmo-home.png",
    "direcao": {
      "nome": "Joe Dante",
      "siteOficial": "https://www.renfieldproductions.com/"
    },
    "roteiro": {
      "nome": "Chris Columbus",
      "siteOficial": null
    },
    "producaoExecutiva": [
      {
        "nome": "Steven Spielberg",
        "siteOficial": "https://amblin.com/about/"
      }
    ],
    "estudios": ["Warner Bros.", "Amblin Entertainment"],
    "sinopseCurta": "Gremlins mistura comédia, terror e clima natalino.",
    "enredo": [
      "Billy Peltzer ganha de seu pai um Mogwai chamado Gizmo como presente de Natal.",
      "Para cuidar da criatura, Billy precisa seguir três regras.",
      "Quando as regras são quebradas, surgem Gremlins que espalham caos por Kingston Falls."
    ]
  }
}
```

## Arquivo elenco.json

O arquivo `elenco.json` guarda a lista de atores e personagens.

```json
{
  "elenco": [
    {
      "nome": "Zach Galligan",
      "personagem": "Billy Peltzer",
      "foto": "assets/images/elenco/zach-galligan.jpg",
      "siteOficial": null
    },
    {
      "nome": "Phoebe Cates",
      "personagem": "Kate Beringer",
      "foto": "assets/images/elenco/phoebe-cates.jpg",
      "siteOficial": null
    }
  ]
}
```

## Arquivo prototipo.json

O arquivo `prototipo.json` guarda textos, cores, rotas e configurações das telas.

```json
{
  "home": {
    "chamada": "DESCUBRA MAIS:",
    "menu": [
      {
        "id": "enredo",
        "titulo": "Enredo",
        "icone": "assets/images/icones/livro.png",
        "rota": "/enredo"
      },
      {
        "id": "elenco",
        "titulo": "Elenco",
        "icone": "assets/images/icones/grupo.png",
        "rota": "/elenco"
      }
    ]
  }
}
```

## Arquivo curiosidades.json

O arquivo `curiosidades.json` guarda as categorias e itens da tela de curiosidades.

```json
{
  "categorias": [
    {
      "id": "easter-eggs",
      "icone": "lampada",
      "titulo": "Easter Eggs e Participações Especiais",
      "itens": [
        "Steven Spielberg aparece rapidamente durante a convenção de inventores.",
        "Jerry Goldsmith aparece na mesma convenção usando um chapéu de cowboy."
      ]
    }
  ]
}
```

## Regra importante

Todo conteúdo visual e textual deve vir dos objetos criados a partir dos arquivos JSON.

As telas podem possuir estrutura fixa de layout, mas dados como título, descrição, nomes, imagens, listas e links devem vir dos objetos.

