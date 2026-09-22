# Dados do filme

## Identificação

| Informação | Dado |
|---|---|
| Título | *Gremlins* |
| Ano | 1984 |
| Direção | Joe Dante |
| Roteiro | Chris Columbus |
| Produção | Michael Finnell |
| Fotografia | John Hora |
| Montagem | Tina Hirsch |
| Direção de arte / produção | James H. Spencer |
| Trilha sonora | Jerry Goldsmith |
| Empresas associadas | Warner Bros. e Amblin Entertainment |
| Gêneros | Comédia e horror / fantasia |
| Duração | 106 minutos |
| Lançamento nos EUA | 8 de junho de 1984 |

Os dados acima são compatíveis com o catálogo da AFI e com a página oficial da Amblin. A AFI registra *Gremlins* como uma produção de 1984, com direção de Joe Dante, roteiro de Chris Columbus, produção de Michael Finnell, duração de 106 minutos e lançamento em 8 de junho de 1984.

## Enredo resumido

O protagonista Billy Peltzer recebe de seu pai uma criatura chamada Gizmo, um Mogwai. Junto com o presente vêm três regras: não molhar a criatura, mantê-la longe de luz forte e nunca alimentá-la depois da meia-noite. O descumprimento dessas regras inicia uma cadeia de acontecimentos que transforma pequenos Mogwais em Gremlins e provoca uma noite de caos em Kingston Falls.

A página oficial da Amblin descreve a mesma premissa básica e destaca as três regras como elemento central da história.

## Personagens e elenco representados no aplicativo

O JSON `assets/data/elenco.json` organiza **9 integrantes/personagens**, cada registro contendo nome, personagem, biografia e, quando disponível, imagem. Entre os nomes presentes estão:

- Howie Mandel — voz de Gizmo
- Zach Galligan — Billy Peltzer
- Phoebe Cates — Kate Beringer
- Hoyt Axton — Rand Peltzer
- Frances Lee McCain — Lynn Peltzer
- Polly Holliday — Ruby Deagle
- Dick Miller — Murray Futterman
- Corey Feldman — Pete Fountaine
- Keye Luke — Sr. Wing / avô

A AFI confirma, entre outros créditos, Zach Galligan como Billy, Phoebe Cates como Kate, Hoyt Axton como Rand Peltzer, Polly Holliday como Mrs. Deagle, Frances Lee McCain como Lynn, Dick Miller como Mr. Futterman, Keye Luke como Grandfather e Corey Feldman como Pete. O catálogo também registra que Howie Mandel forneceu a voz de Gizmo e não recebeu crédito na tela no lançamento original.

## Contexto do filme

*Gremlins* combina fantasia, humor e horror em torno de uma criatura aparentemente inofensiva e das consequências do descumprimento de regras simples. O filme também ficou associado à discussão sobre a classificação indicativa nos Estados Unidos em 1984. A AFI registra que *Gremlins* foi lançado originalmente com classificação **PG**, e que a controvérsia daquele período coincidiu com a proposta de criação do **PG-13** pela MPAA. Portanto, na documentação do projeto, é mais preciso dizer que *Gremlins* **participou do contexto que impulsionou o debate** sobre a nova categoria, e não que recebeu PG-13 no lançamento.

## Estrutura de dados utilizada no aplicativo

Os dados informativos do aplicativo são separados em cinco arquivos JSON:

- `enredo.json` → parágrafos do enredo.
- `elenco.json` → lista de integrantes do elenco/personagens.
- `detalhes.json` → introdução, seções, bullets e parágrafos de detalhes.
- `curiosidades.json` → curiosidades organizadas por seções.
- `links.json` → grupos de links externos.

Essa divisão permite alterar textos e adicionar itens sem precisar reconstruir a interface das telas.
