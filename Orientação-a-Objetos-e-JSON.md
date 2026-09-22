# POO e JSON

## 1. Programação Orientada a Objetos (POO)

O aplicativo foi desenvolvido em Flutter/Dart utilizando programação orientada a objetos. A estrutura foi organizada em classes responsáveis pelas telas, pelos modelos de dados e pelos componentes reutilizáveis da interface.

### Principais classes

| Classe | Arquivo | Responsabilidade |
|---|---|---|
| `GremlinsApp` | `lib/main.dart` | Inicializa o aplicativo e configura o `MaterialApp`. |
| `HomeScreen` | `lib/screens/home_screen.dart` | Exibe a tela inicial e o menu de navegação. |
| `EnredoScreen` | `lib/screens/enredo_screen.dart` | Carrega e apresenta o enredo. |
| `ElencoScreen` | `lib/screens/elenco_screen.dart` | Carrega e apresenta o elenco. |
| `DetalhesScreen` | `lib/screens/detalhes_screen.dart` | Apresenta os dados técnicos e informações do filme. |
| `CuriosidadesScreen` | `lib/screens/curiosidades_screen.dart` | Apresenta as curiosidades. |
| `LinksScreen` | `lib/screens/links_screen.dart` | Apresenta links e realiza a navegação externa. |
| `CastMember` | `lib/screens/elenco_screen.dart` | Representa os dados de cada integrante do elenco. |
| `BulletData` | `lib/models/content_models.dart` | Representa um item de lista com destaque em negrito. |
| `ContentSection` | `lib/models/content_models.dart` | Representa uma seção de conteúdo. |
| `ContentPage` | `lib/models/content_models.dart` | Representa uma página completa de conteúdo. |
| `LinkItem` | `lib/models/content_models.dart` | Representa um link individual. |
| `LinkSection` | `lib/models/content_models.dart` | Representa um grupo de links. |
| `LinksPage` | `lib/models/content_models.dart` | Representa a estrutura completa da página de links. |
| `BackButtonBar` | `lib/widgets/back_button_bar.dart` | Componente reutilizável para retornar à tela anterior. |
| `SectionTitle` | `lib/widgets/content_widgets.dart` | Componente reutilizável para títulos de seção. |
| `BulletItem` | `lib/widgets/content_widgets.dart` | Componente para apresentação dos itens de lista. |
| `DashedBorderBox` | `lib/widgets/dashed_border_box.dart` | Componente visual com borda tracejada personalizada. |

### Relação entre POO e as telas

Cada tela é representada por uma classe e possui métodos responsáveis pela construção da interface e pelo carregamento dos dados. Os modelos de dados também são representados por classes, permitindo que as informações obtidas dos arquivos JSON sejam transformadas em objetos antes de serem apresentadas.

Um exemplo é a classe `CastMember`: cada integrante do elenco é convertido em um objeto dessa classe. Dessa forma, a interface acessa atributos como `actorName`, `character`, `bio` e `imageAsset` em vez de trabalhar diretamente com textos soltos.

## 2. Uso de JSON

Todo o conteúdo informativo principal do aplicativo é armazenado em arquivos JSON dentro da pasta `assets/data/`. Isso permite separar os dados da interface e evita colocar o conteúdo diretamente como textos estáticos no código das telas.

### Arquivos JSON utilizados

| Arquivo | Estrutura principal | Uso |
|---|---|---|
| `enredo.json` | Lista de textos | Armazena os parágrafos do enredo. |
| `elenco.json` | Lista de objetos | Armazena atores, personagens, biografias e imagens. |
| `detalhes.json` | Objeto com introdução e seções | Armazena dados técnicos e informações do filme. |
| `curiosidades.json` | Objeto com introdução e seções | Armazena as curiosidades. |
| `links.json` | Objeto com grupos e links | Armazena os links utilizados na navegação externa. |

### Estrutura dos arquivos

#### `enredo.json`

```json
[
  "Parágrafo do enredo...",
  "Segundo parágrafo..."
]
```

O arquivo é convertido em `List<String>`.

#### `elenco.json`

```json
[
  {
    "actorName": "Nome do ator",
    "character": "Personagem",
    "bio": "Biografia...",
    "imageAsset": "assets/images/cast/exemplo.jpg"
  }
]
```

Cada objeto é convertido em uma instância de `CastMember`, formando uma `List<CastMember>`.

#### `detalhes.json` e `curiosidades.json`

A estrutura utiliza uma página com introdução e várias seções, permitindo que novas seções sejam adicionadas diretamente no JSON sem a necessidade de criar novos widgets para cada uma delas.

Exemplo:

```json
{
  "intro": "Texto introdutório...",
  "sections": [
    {
      "emoji": "🎬",
      "title": "Título da seção",
      "intro": "Introdução opcional",
      "bullets": [
        {
          "bold": "Informação principal",
          "text": "Complemento da informação."
        }
      ],
      "paragraphs": [
        "Parágrafo complementar..."
      ]
    }
  ]
}
```

Esses dados são transformados em objetos `ContentPage`, `ContentSection` e `BulletData`.

#### `links.json`

```json
{
  "sections": [
    {
      "title": "Sites oficiais",
      "links": [
        {
          "label": "Nome do site",
          "url": "https://exemplo.com"
        }
      ]
    }
  ]
}
```

Os dados são transformados em objetos `LinksPage`, `LinkSection` e `LinkItem`.

## 3. Funcionamento conjunto de POO e JSON

O fluxo adotado pelo aplicativo pode ser representado da seguinte forma:

```text
Arquivo JSON
      ↓
rootBundle.loadString()
      ↓
jsonDecode()
      ↓
Classes de modelo
      ↓
Objetos / listas de objetos
      ↓
FutureBuilder
      ↓
Widgets da interface
```

Assim, os dados são carregados dos arquivos JSON, convertidos em objetos por meio das classes do projeto e finalmente utilizados pelos widgets das telas.

### Exemplo no elenco

```dart
final raw = await rootBundle.loadString('assets/data/elenco.json');
final data = jsonDecode(raw) as List;
return data
    .map((e) => CastMember.fromJson(e as Map<String, dynamic>))
    .toList();
```

Nesse processo, o JSON fornece os dados e a classe `CastMember` organiza essas informações em objetos que podem ser utilizados pela tela `ElencoScreen`.

## 4. Benefícios dessa implementação

A utilização conjunta de POO e JSON permite:

- separar dados, regras e interface;
- reutilizar classes e widgets;
- facilitar a manutenção do aplicativo;
- alterar ou acrescentar informações sem precisar reescrever a estrutura visual das telas;
- atender ao requisito da atividade de utilizar conteúdo proveniente de objetos e listas carregadas de arquivos JSON.
