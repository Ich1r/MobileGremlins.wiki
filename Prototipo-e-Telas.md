# Protótipo

## Visão geral

Antes da implementação em Flutter, foi desenvolvido um protótipo das telas do aplicativo. A versão implementada no código mantém, de forma geral, a mesma estrutura visual e organização planejadas no protótipo, com os conteúdos sendo carregados pelos arquivos JSON e as funcionalidades previstas sendo adaptadas para o aplicativo final.

A seção abaixo apresenta, para cada tela, um espaço para inserir **a imagem do protótipo** e, logo em seguida, **a imagem do resultado final no aplicativo**.

### Mapa de navegação

```mermaid
flowchart TD
    A[Home / Gremlins] --> B[Enredo]
    A --> C[Elenco]
    A --> D[Detalhes]
    A --> E[Curiosidades]
    A --> F[Links]
    B --> A
    C --> A
    D --> A
    E --> A
    F --> A
    F --> G[Navegador externo]
```

## Tela 1 — Home

### Finalidade

É a tela de entrada do aplicativo. Apresenta a identidade visual do projeto e oferece os principais caminhos de navegação:

- Enredo
- Elenco
- Detalhes
- Curiosidades
- Links e sites relacionados

### Imagem do protótipo

<img width="291" height="640" alt="image" src="https://github.com/user-attachments/assets/dfec9e99-27ab-4e7f-bb5f-fabbd1871b7c" />

### Resultado da implementação

<img width="922" height="960" alt="image" src="https://github.com/user-attachments/assets/43d52f12-a0cf-4523-be10-5945f853841b" />

### Composição visual implementada

A parte superior utiliza fundo roxo, título “Gremlins” e uma imagem circular do Gizmo. O centro da tela traz quatro cartões organizados em duas linhas. O rodapé possui um botão destinado à tela de links.

## Tela 2 — Enredo

### Finalidade

Apresentar o enredo completo do filme de forma contínua e legível.

### Imagem do protótipo

<img width="301" height="657" alt="image" src="https://github.com/user-attachments/assets/bc557181-1b6a-4155-bacc-a45f81249df0" />

### Resultado da implementação

<img width="921" height="959" alt="image" src="https://github.com/user-attachments/assets/862ed79b-004a-4e0c-80eb-5d79c32ac563" />

### Composição visual implementada

- botão “Back” no topo;
- título “Enredo”;
- texto carregado de `enredo.json`;
- caixa com borda tracejada personalizada para destacar o conteúdo.

## Tela 3 — Elenco

### Finalidade

Exibir os personagens principais/integrantes selecionados no projeto, mostrando nome, personagem, biografia e imagem.

### Imagem do protótipo

<img width="299" height="662" alt="image" src="https://github.com/user-attachments/assets/ea5739a5-f351-4446-88d2-377583e52439" />

### Resultado da implementação

<img width="925" height="958" alt="image" src="https://github.com/user-attachments/assets/41520919-d347-431c-9b7a-ccf35e2ba78e" />

### Composição visual implementada

Cada integrante aparece em um cartão separado dentro de uma `ListView.separated`. O avatar possui 56×56 pixels e utiliza a imagem indicada no JSON; em caso de falha, é mostrado um placeholder.

## Tela 4 — Detalhes

### Finalidade

Apresentar informações ampliadas sobre regras do Mogwai, bastidores de produção e características do filme.

### Imagem do protótipo

<img width="298" height="646" alt="image" src="https://github.com/user-attachments/assets/072bac2a-376e-4a29-8a1e-9bfb6a56862d" />

### Resultado da implementação

<img width="925" height="941" alt="image" src="https://github.com/user-attachments/assets/bbb290af-0742-4d3a-8308-3b0880fa5848" />

### Composição visual implementada

- imagem de capa no topo;
- botão “Back” sobre a imagem;
- título “Detalhes”;
- introdução geral;
- seções com emoji, título, introdução, bullets e/ou parágrafos.

## Tela 5 — Curiosidades

### Finalidade

Apresentar fatos adicionais sobre participações, roteiro original, efeitos especiais e legado cultural.

### Imagem do protótipo

<img width="294" height="644" alt="image" src="https://github.com/user-attachments/assets/e5dd972a-62f5-4d17-9af0-b72664ad6048" />

### Resultado da implementação

<img width="926" height="964" alt="image" src="https://github.com/user-attachments/assets/26aacdd8-5925-4bd8-bab1-481cd77883b5" />

### Composição visual implementada

A estrutura é semelhante à tela de Detalhes, mas utiliza os dados de `curiosidades.json` e a imagem `gizmo_curiosidades.jpg`.

## Tela 6 — Links

### Finalidade

Reunir links externos relacionados ao filme e aos profissionais envolvidos.

### Imagem do protótipo

<img width="294" height="639" alt="image" src="https://github.com/user-attachments/assets/40c8faa8-3446-4cc1-95e7-c1947c58e327" />

### Resultado da implementação

<img width="928" height="963" alt="image" src="https://github.com/user-attachments/assets/a99086c8-b40d-4995-af69-d2d442c68ac0" />

### Composição visual implementada

A tela possui cabeçalho roxo com título e imagem do Gizmo, seguida de grupos de links. Cada item pode ser selecionado para abrir o endereço no navegador externo.