

O aplicativo **Gremlins Mobile** funciona como uma pequena enciclopédia mobile sobre o filme **Gremlins (1984)**.

A proposta é reunir as informações principais da obra em uma navegação simples, visual e organizada. O usuário inicia na tela principal e escolhe qual área deseja acessar.

## Objetivo do aplicativo

O objetivo do aplicativo é apresentar, de forma completa, informações relevantes sobre o filme designado para a dupla.

O app deve conter:

- Enredo do filme.
- Dados técnicos.
- Elenco.
- Detalhes de produção.
- Curiosidades.
- Links oficiais ou institucionais, quando existirem.

## Organização das telas

O aplicativo será dividido em cinco telas:

- **Tela Inicial:** apresenta o nome do filme, imagem principal e botões de navegação.
- **Tela Enredo:** mostra o resumo completo da história.
- **Tela Elenco:** lista atores, personagens e possíveis links oficiais.
- **Tela Detalhes:** apresenta regras dos Mogwai, bastidores e dados de produção.
- **Tela Curiosidades:** reúne fatos extras, referências e informações especiais.

## Navegação

A navegação começa pela tela inicial. Nela, o usuário encontra quatro botões:

- **Enredo**
- **Elenco**
- **Detalhes**
- **Curiosidades**

Cada botão leva para uma tela específica usando rotas do aplicativo.

Exemplo de rotas:

- `/enredo`
- `/elenco`
- `/detalhes`
- `/curiosidades`

Nas telas internas, o botão **Back** retorna para a tela anterior.

## Conteúdo dinâmico

Todo conteúdo do aplicativo deve ser carregado de objetos criados a partir de arquivos JSON.

Isso significa que textos como enredo, nomes de atores, personagens, curiosidades e dados técnicos não devem ficar escritos diretamente nos widgets. Os widgets devem apenas exibir os valores que vierem dos objetos.

