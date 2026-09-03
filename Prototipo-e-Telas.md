# Protótipo e Telas

Esta página apresenta as telas do protótipo e descreve a finalidade de cada tela, os widgets utilizados nos elementos visuais e as classes, atributos ou métodos associados.

## Tela Inicial

![Tela inicial](https://github.com/Ich1r/MobileGremlins/blob/main/assets/prototipo/mobile1.png?raw=true)


### Finalidade da tela

A tela inicial apresenta o tema do aplicativo e permite que o usuário escolha qual conteúdo deseja acessar.

### Elementos visuais

- **Título Gremlins**
  - Widget utilizado: `Text`
  - Classe/atributo associado: `Filme.titulo`
  - O texto vem do arquivo `filme.json`.

- **Imagem principal do Gizmo**
  - Widget utilizado: `Image.asset` com `ClipOval`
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

## Tela Enredo

![Tela enredo](https://github.com/Ich1r/MobileGremlins/blob/main/assets/prototipo/mobile2.png?raw=true)

### Finalidade da tela

A tela de enredo apresenta a história principal do filme, explicando quem é Gizmo, quais são as regras dos Mogwai e como os Gremlins passam a ameaçar a cidade.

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

## Tela Elenco

![Tela elenco](https://github.com/Ich1r/MobileGremlins/blob/main/assets/prototipo/mobile3.png?raw=true)

### Finalidade da tela

A tela de elenco lista os atores e personagens do filme. Quando existir link oficial confiável, o item do elenco poderá direcionar o usuário para o site correspondente.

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

## Tela Detalhes

![Tela detalhes](https://github.com/Ich1r/MobileGremlins/blob/main/assets/prototipo/mobile4.png?raw=true)

### Finalidade da tela

A tela de detalhes apresenta informações complementares do filme, como as três regras dos Mogwai, dados de produção, bastidores e informações técnicas.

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

## Tela Curiosidades

![Tela curiosidades](https://github.com/Ich1r/MobileGremlins/blob/main/assets/prototipo/mobile5.png?raw=true)

### Finalidade da tela

A tela de curiosidades mostra fatos especiais sobre o filme, incluindo referências, participações, roteiro original e efeitos práticos usados na produção.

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

