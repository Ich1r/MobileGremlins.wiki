# Descrição dos elementos

## 1. Arquitetura orientada a objetos

O projeto utiliza classes para representar a aplicação, as telas, os dados e os componentes reutilizáveis da interface. Os principais elementos orientados a objetos são:

| Classe | Arquivo | Responsabilidade |
|---|---|---|
| `GremlinsApp` | `lib/main.dart` | Inicializa o aplicativo e define o `MaterialApp`. |
| `HomeScreen` | `lib/screens/home_screen.dart` | Tela inicial e menu principal. |
| `EnredoScreen` | `lib/screens/enredo_screen.dart` | Leitura e exibição do enredo. |
| `ElencoScreen` | `lib/screens/elenco_screen.dart` | Leitura e exibição dos integrantes do elenco. |
| `DetalhesScreen` | `lib/screens/detalhes_screen.dart` | Exibição dos detalhes do filme. |
| `CuriosidadesScreen` | `lib/screens/curiosidades_screen.dart` | Exibição das curiosidades. |
| `LinksScreen` | `lib/screens/links_screen.dart` | Exibição dos links e navegação externa. |
| `CastMember` | `lib/screens/elenco_screen.dart` | Modelo de dados de cada integrante/personagem. |
| `BulletData` | `lib/models/content_models.dart` | Modelo de um item com marcador/bullet. |
| `ContentSection` | `lib/models/content_models.dart` | Modelo de uma seção de conteúdo. |
| `ContentPage` | `lib/models/content_models.dart` | Modelo completo de uma página com introdução e seções. |
| `LinkItem` | `lib/models/content_models.dart` | Modelo de um link individual. |
| `LinkSection` | `lib/models/content_models.dart` | Modelo de um grupo de links. |
| `LinksPage` | `lib/models/content_models.dart` | Modelo da página de links. |
| `BackButtonBar` | `lib/widgets/back_button_bar.dart` | Botão de retorno reutilizável. |
| `SectionTitle` | `lib/widgets/content_widgets.dart` | Título de seção com emoji. |
| `BulletItem` | `lib/widgets/content_widgets.dart` | Renderização dos bullets. |
| `DashedBorderBox` | `lib/widgets/dashed_border_box.dart` | Caixa personalizada com borda tracejada. |
| `_MenuCard` | `lib/screens/home_screen.dart` | Cartão de navegação da Home. |
| `_LinksFooterButton` | `lib/screens/home_screen.dart` | Botão de acesso à tela de Links. |
| `_CastCard` | `lib/screens/elenco_screen.dart` | Cartão de cada integrante do elenco. |
| `_LinksSection` | `lib/screens/links_screen.dart` | Grupo visual de links. |
| `_LinkRow` | `lib/screens/links_screen.dart` | Linha clicável de um link. |

## 2. Tela Home — elementos, widgets e associações

| Elemento visual | Widget Flutter | Classe / atributo / método associado | Função |
|---|---|---|---|
| Estrutura da tela | `Scaffold` | `HomeScreen.build()` | Monta a tela principal. |
| Área superior roxa | `Container` | `AppColors.purple` | Identidade visual do cabeçalho. |
| Título “Gremlins” | `Text` + `Transform.rotate` | `AppTextStyles.logo` | Exibe a marca visual do aplicativo. |
| Imagem circular do Gizmo | `Container` + `DecorationImage` | `AssetImage('assets/images/gizmo_hero.webp')` | Ilustração principal da Home. |
| “DESCUBRA MAIS” | `Text` | `AppTextStyles.sectionLabel` | Título do menu. |
| Cartão Enredo | `_MenuCard` + `InkWell` | `Navigator.push(... EnredoScreen())` | Abre a tela de Enredo. |
| Cartão Elenco | `_MenuCard` + `InkWell` | `Navigator.push(... ElencoScreen())` | Abre a tela de Elenco. |
| Cartão Detalhes | `_MenuCard` + `InkWell` | `Navigator.push(... DetalhesScreen())` | Abre a tela de Detalhes. |
| Cartão Curiosidades | `_MenuCard` + `InkWell` | `Navigator.push(... CuriosidadesScreen())` | Abre a tela de Curiosidades. |
| Botão de Links | `_LinksFooterButton` + `GestureDetector` | `widget.onTap` / `Navigator.push(... LinksScreen())` | Abre a tela de Links. |
| Efeito de toque do botão | `AnimatedScale` | `_pressed` e `_setPressed()` | Dá retorno visual ao toque. |
| Acessibilidade | `Semantics` | `label: 'Abrir links e sites oficiais'` | Identifica a função do botão. |

## 3. Tela Enredo

| Elemento visual | Widget Flutter | Classe / atributo / método associado | Função |
|---|---|---|---|
| Estrutura | `Scaffold` | `_EnredoScreenState.build()` | Tela do enredo. |
| Botão voltar | `BackButtonBar` | `Navigator.of(context).maybePop()` | Retorna para a tela anterior. |
| Título | `Text` | `AppTextStyles.screenTitle` | Identifica a seção. |
| Carregamento assíncrono | `FutureBuilder<List<String>>` | `_futureParagrafos` | Aguarda a leitura do JSON. |
| Leitura do JSON | `rootBundle.loadString` + `jsonDecode` | `_loadEnredo()` | Carrega `assets/data/enredo.json`. |
| Conteúdo rolável | `SingleChildScrollView` | `paragrafos.join('\n\n')` | Exibe todos os parágrafos. |
| Moldura | `DashedBorderBox` | `CustomPainter` privado | Cria a borda tracejada bicolor. |
| Texto | `Text` | `AppTextStyles.bodyBold` | Mostra o enredo em alinhamento justificado. |
| Estado de erro | `Text` | `snapshot.hasError` | Informa quando o JSON não pode ser carregado. |

## 4. Tela Elenco

| Elemento visual | Widget Flutter | Classe / atributo / método associado | Função |
|---|---|---|---|
| Estrutura | `Scaffold` | `_ElencoScreenState.build()` | Tela do elenco. |
| Botão voltar | `BackButtonBar` | `Navigator.of(context).maybePop()` | Retorna. |
| Título | `Text` | texto “Elenco” | Identifica a seção. |
| Carregamento assíncrono | `FutureBuilder<List<CastMember>>` | `_futureElenco` | Aguarda a leitura do JSON. |
| Leitura do JSON | `rootBundle.loadString` + `jsonDecode` | `loadElenco()` | Carrega `assets/data/elenco.json`. |
| Lista | `ListView.separated` | `elenco`, `itemBuilder` | Gera um card por integrante. |
| Card | `_CastCard` | `number` e `member` | Mostra os dados de cada integrante. |
| Foto | `ClipOval` + `Image.asset` | `member.imageAsset` | Exibe a foto cadastrada no JSON. |
| Placeholder | `_AvatarPlaceholder` | `errorBuilder` / ausência de imagem | Mantém o layout quando a foto falha. |
| Nome | `Text` | `member.actorName` | Vem do objeto `CastMember`. |
| Personagem | `Text` | `member.character` | Vem do objeto `CastMember`. |
| Biografia | `Text` | `member.bio` | Vem do objeto `CastMember`. |

## 5. Telas Detalhes e Curiosidades

A estrutura das duas telas é intencionalmente reutilizável.

| Elemento visual | Widget Flutter | Classe / atributo / método associado | Função |
|---|---|---|---|
| Estrutura principal | `Scaffold` + `Stack` | `DetalhesScreen` / `CuriosidadesScreen` | Organiza imagem, conteúdo e botão voltar. |
| Imagem de capa | `Image.asset` | `gizmo_detalhes.webp` / `gizmo_curiosidades.jpg` | Cabeçalho visual. |
| Botão voltar sobre a capa | `BackButtonBar(light: true)` | `maybePop()` | Retorno com texto claro sobre fundo escuro. |
| Carregamento | `FutureBuilder<ContentPage>` | `_futurePage` | Aguarda conteúdo do JSON. |
| Leitura de dados | `rootBundle.loadString` + `jsonDecode` | `_loadDetalhes()` / `_loadCuriosidades()` | Converte JSON em `ContentPage`. |
| Conteúdo rolável | `SingleChildScrollView` | `page.sections` | Permite leitura de todo o conteúdo. |
| Título | `Text` | `AppTextStyles.screenTitle` | “Detalhes” ou “Curiosidades”. |
| Introdução | `Text` | `page.intro` | Texto geral da página, vindo do JSON. |
| Título das seções | `SectionTitle` | `section.emoji`, `section.title` | Renderiza título e emoji. |
| Introdução da seção | `Text` | `section.intro` | Opcional. |
| Bullets | `BulletItem` | `section.bullets` | Lista com trecho em negrito. |
| Parágrafos | `Text` | `section.paragraphs` | Conteúdo adicional da seção. |

## 6. Tela Links

| Elemento visual | Widget Flutter | Classe / atributo / método associado | Função |
|---|---|---|---|
| Cabeçalho | `Container` | `AppColors.purple` | Identidade visual. |
| Botão voltar | `BackButtonBar(light: true)` | `maybePop()` | Retorna. |
| Imagem do Gizmo | `Container` + `DecorationImage` | `gizmo_hero.webp` | Identidade visual da tela. |
| Carregamento | `FutureBuilder<LinksPage>` | `_futurePage` | Aguarda `links.json`. |
| Lista | `ListView` | `page.sections` | Mostra os grupos de links. |
| Grupo | `_LinksSection` | `LinkSection` | Organiza cada conjunto de links. |
| Linha clicável | `_LinkRow` + `InkWell` | `onTap: () => onTap(item.url)` | Dispara a abertura do link. |
| Ícone de abertura | `Icon(Icons.open_in_new_rounded)` | `_LinkRow` | Indica navegação externa. |
| Abertura externa | `url_launcher` | `_openLink(context, url)` | Verifica e abre a URL no navegador. |

## 7. Widgets reutilizáveis

### `BackButtonBar`

Componente único usado em várias telas. Recebe o parâmetro `light`, permitindo adaptar a cor do botão quando ele aparece sobre uma imagem.

### `SectionTitle`

Recebe `emoji` e `title`, evitando duplicação de código nas telas de Detalhes e Curiosidades.

### `BulletItem`

Recebe `bold` e `text` e usa `RichText`/`TextSpan` para deixar apenas o trecho inicial em negrito.

### `DashedBorderBox`

Utiliza `CustomPainter` para desenhar manualmente uma borda tracejada alternando duas cores.

## 8. Tema visual

A classe `AppColors` centraliza a paleta e `AppTextStyles` centraliza estilos tipográficos. O tema principal é criado por `buildGremlinsTheme()`.

Cores principais utilizadas no código:

- Roxo: `#7C78E6`
- Roxo escuro: `#5A56C8`
- Vermelho: `#E94E4E`
- Creme: `#F5F2EB`
- Fundo: branco
- Texto escuro: `#2B2B2B`

Essa separação facilita a manutenção do projeto e reforça o uso de orientação a objetos e reutilização de componentes.
