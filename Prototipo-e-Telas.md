# Protótipo e Telas

Esta página apresenta as telas do protótipo e descreve a finalidade de cada tela, a localização e uso das imagens, os widgets utilizados nos elementos visuais e as classes, atributos ou métodos associados.

---

## Tela Inicial

<img width="876" height="1789" alt="image" src="https://github.com/user-attachments/assets/025cc8e1-da36-47b3-9d42-5a2edbe063a2" />

### Finalidade da tela

A tela inicial apresenta o tema do aplicativo, exibe a identidade visual principal do filme e permite que o usuário escolha qual área de conteúdo deseja navegar.

### Localização das imagens nesta tela

- **Imagem Principal do Gizmo e Título:** Localizada no topo/centro da tela, em um círculo com corte arredondado, tendo o título "Gremlins" sobreposto em curva vermelha na parte superior.
- **Ícones dos Botões:** Localizados dentro de cada card no grid de navegação (Grid 2x2), posicionados acima dos textos explicativos de cada botão.

### Elementos visuais

- **Título Gremlins**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `Filme.titulo`
  - O texto vem do arquivo `filme.json`.

- **Imagem principal do Gizmo**
  - Widget utilizado: `Image.asset` com `ClipOval` e `Stack`
  - Classe/atributo associado: `Filme.imagemPrincipal`
  - O caminho da imagem vem do arquivo `filme.json`.

- **Texto "DESCUBRA MAIS:"**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `HomeConfig.chamada`
  - O texto vem do arquivo `prototipo.json`.

- **Botões Enredo, Elenco, Detalhes e Curiosidades**
  - Widget utilizado: `GridView.count`, `InkWell`, `Container`, `Icon` e `Text`
  - Classe/atributo associado: `List<MenuItemApp>`
  - Cada botão usa `MenuItemApp.titulo`, `MenuItemApp.icone` e `MenuItemApp.rota`.

- **Ação dos botões**
  - Método associado: `NavegacaoService.abrirTela(item.rota)`
  - A rota de cada botão vem do arquivo `prototipo.json`.

---

## Tela Enredo

<img width="873" height="1792" alt="image" src="https://github.com/user-attachments/assets/ffba1a44-c1c1-432e-bff0-e24c5a032a20" />

### Finalidade da tela

A tela de enredo apresenta a história principal do filme, explicando quem é Gizmo, quais são as regras dos Mogwai e como os Gremlins passam a ameaçar a cidade.

### Localização das imagens nesta tela

- **Imagem de Fundo:** Ocupa toda a extensão do fundo do dispositivo (`Positioned.fill`), cobrindo a tela do topo ao rodapé, posicionada atrás do texto de leitura e coberta por um filtro de opacidade transparente.

### Elementos visuais

- **Imagem de fundo**
  - Widget utilizado: `Stack`, `Positioned.fill` e `Image.asset`
  - Classe/atributo associado: `TelaConteudo.imagemFundo`
  - O caminho da imagem vem do arquivo `prototipo.json`.

- **Camada transparente sobre o fundo**
  - Widget utilizado: `Container`
  - Classe/atributo associado: `TelaConteudo.overlayOpacity`
  - A opacidade vem do arquivo `prototipo.json`.

- **Botão Back**
  - Widget utilizado: `IconButton` e `TextButton`
  - Método associado: `NavegacaoService.voltar()`

- **Título Enredo**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `TelaConteudo.titulo`
  - O título vem do arquivo `prototipo.json`.

- **Texto do enredo**
  - Widget utilizado: `SingleChildScrollView`, `Column` e `Text`
  - Classe/atributo associado: `Filme.enredo`
  - Os parágrafos vêm do arquivo `filme.json`.

---

## Tela Elenco

<img width="863" height="1800" alt="image" src="https://github.com/user-attachments/assets/bd21e240-8507-4004-9fc5-42965f079f30" />

### Finalidade da tela

A tela de elenco lista os atores e personagens do filme. Quando existir link oficial confiável, o item do elenco poderá direcionar o usuário para o site correspondente.

### Localização das imagens nesta tela

- **Fotos dos Atores:** Localizadas no canto esquerdo de cada card individual de ator (`ElencoCard`), organizadas em uma lista vertical rolável.

### Elementos visuais

- **Botão Back**
  - Widget utilizado: `IconButton` e `TextButton`
  - Método associado: `NavegacaoService.voltar()`

- **Título Elenco**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `TelaConteudo.titulo`
  - O título vem do arquivo `prototipo.json`.

- **Ícone de estrela**
  - Widget utilizado: `Icon`
  - Classe/atributo associado: `TelaConteudo.iconeTitulo`
  - O ícone vem do arquivo `prototipo.json`.

- **Lista de atores**
  - Widget utilizado: `ListView.builder`
  - Classe/atributo associado: `List<PessoaElenco>`
  - A lista vem do arquivo `elenco.json`.

- **Card de ator**
  - Widget utilizado: `Card` ou `Container` com `BoxDecoration`
  - Classe associada: `ElencoCard`
  - O card recebe um objeto `PessoaElenco`.

- **Foto do ator**
  - Widget utilizado: `Image.asset` com `ClipRRect`
  - Classe/atributo associado: `PessoaElenco.foto`

- **Nome do ator**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `PessoaElenco.nome`

- **Nome do personagem**
  - Widget utilizado: `Text` ou `RichText`
  - Classe/atributo associado: `PessoaElenco.personagem`

- **Link oficial**
  - Widget utilizado: `InkWell` ou `TextButton`
  - Classe/atributo associado: `PessoaElenco.siteOficial`
  - Método associado: `NavegacaoService.abrirUrl(ator.siteOficial)`
  - O botão só aparece se `siteOficial` não for `null`.

---

## Tela Detalhes

<img width="863" height="1800" alt="image" src="https://github.com/user-attachments/assets/bab84611-df2f-44a3-ab0c-a2047e3c4864" />

### Finalidade da tela

A tela de detalhes apresenta informações complementares do filme, como as três regras dos Mogwai, dados de produção, bastidores e informações técnicas.

### Localização das imagens nesta tela

- **Banner Superior:** Localizado no topo da tela, ocupando toda a largura horizontal e ficando posicionado logo abaixo do botão de navegação e acima do título e textos detalhados.

### Elementos visuais

- **Banner superior**
  - Widget utilizado: `SizedBox` e `Image.asset`
  - Classe/atributo associado: `TelaConteudo.banner`
  - O caminho da imagem vem do arquivo `prototipo.json`.

- **Botão Back**
  - Widget utilizado: `IconButton` e `TextButton`
  - Método associado: `NavegacaoService.voltar()`

- **Título Detalhes**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `TelaConteudo.titulo`
  - O título vem do arquivo `prototipo.json`.

- **Texto introdutório**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `Filme.sinopseCurta`
  - O texto vem do arquivo `filme.json`.

- **Seções de detalhes**
  - Widget utilizado: `Column`, `ListView` e `Text`
  - Classe/atributo associado: `List<SecaoConteudo>`
  - As seções vêm do arquivo `filme.json`.

- **Lista das três regras**
  - Widget utilizado: `Column` com itens em `Text`
  - Classe/atributo associado: `SecaoConteudo.itens`
  - Os itens vêm do arquivo `filme.json`.

---

## Tela Curiosidades

<img width="889" height="1807" alt="image" src="https://github.com/user-attachments/assets/a07b7a8b-71a9-4674-a307-482cc29e5db9" />

### Finalidade da tela

A tela de curiosidades mostra fatos especiais sobre o filme, incluindo referências, participações, roteiro original e efeitos práticos usados na produção.

### Localização das imagens nesta tela

- **Imagem de Fundo:** Ocupa a totalidade da tela ao fundo (`Positioned.fill`), servindo como plano de fundo temático coberto por um container semitransparente para permitir leitura fluida.

### Elementos visuais

- **Imagem de fundo**
  - Widget utilizado: `Stack`, `Positioned.fill` e `Image.asset`
  - Classe/atributo associado: `TelaConteudo.imagemFundo`
  - O caminho da imagem vem do arquivo `curiosidades.json`.

- **Camada de leitura**
  - Widget utilizado: `Container`
  - Classe/atributo associado: `TelaConteudo.overlayOpacity`
  - A opacidade vem do arquivo `curiosidades.json`.

- **Botão Back**
  - Widget utilizado: `IconButton` e `TextButton`
  - Método associado: `NavegacaoService.voltar()`

- **Título Curiosidades**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `TelaConteudo.titulo`
  - O título vem do arquivo `curiosidades.json`.

- **Categorias de curiosidades**
  - Widget utilizado: `ListView.builder`
  - Classe/atributo associado: `List<Curiosidade>`
  - As categorias vêm do arquivo `curiosidades.json`.

- **Título da categoria**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `Curiosidade.titulo`

- **Ícone da categoria**
  - Widget utilizado: `Icon`
  - Classe/atributo associado: `Curiosidade.icone`

- **Itens da categoria**
  - Widget utilizado: `Column` e `Text`
  - Classe/atributo associado: `Curiosidade.itens`

---

## Tela Sites Oficiais

<img width="876" height="1800" alt="image" src="https://github.com/user-attachments/assets/37a9ea36-2cba-4120-9dac-c90337570953" />

### Finalidade da tela

A tela de sites oficiais reúne hiperlinks externos que direcionam o usuário para páginas oficiais do filme, lojas, redes sociais, perfis dos atores, diretores e estúdios envolvidos na produção.

### Localização das imagens nesta tela

- **Logo/Imagem de Cabeçalho:** Localizada na área central superior da tela, acima da lista de categorias, trazendo a arte circular do Gizmo com a logo estilizada em vermelho.

### Elementos visuais

- **Cabeçalho Ilustrado**
  - Widget utilizado: `Image.asset` e `Center`
  - Classe/atributo associado: `TelaSites.headerImage`
  - O caminho da imagem vem do arquivo `sites_oficiais.json`.

- **Botão Back**
  - Widget utilizado: `TextButton` ou `IconButton` com ícone `< Back`
  - Método associado: `NavegacaoService.voltar()`

- **Título da Tela ("Gremlins")**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `TelaSites.titulo`

- **Categorias de Links ("Sites oficiais de Gremlins", "Pessoas do filme", "Fóruns e comunidades")**
  - Widget utilizado: `Text` com formatação em negrito/sublinhado
  - Classe/atributo associado: `CategoriaLink.nome`

- **Lista de Links Externos**
  - Widget utilizado: `ListView.builder`, `Column`, `Row` e `RichText`
  - Classe/atributo associado: `List<LinkOficial>`
  - Os dados da lista vêm do arquivo `sites_oficiais.json`.

- **Ação do Link**
  - Método associado: `NavegacaoService.abrirUrl(link.url)`

