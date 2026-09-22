# Funcionalidades e implementações

## 1. Leitura dos dados em JSON

Uma das características centrais do aplicativo é separar o conteúdo informativo da construção visual das telas.

### Fluxo utilizado

```text
Arquivo JSON
   ↓
rootBundle.loadString(...)
   ↓
jsonDecode(...)
   ↓
Factory / classe de modelo
   ↓
Objeto ou lista de objetos
   ↓
FutureBuilder
   ↓
Widget de interface
```

### Arquivos

| Arquivo | Objeto/lista resultante | Tela |
|---|---|---|
| `assets/data/enredo.json` | `List<String>` | Enredo |
| `assets/data/elenco.json` | `List<CastMember>` | Elenco |
| `assets/data/detalhes.json` | `ContentPage` | Detalhes |
| `assets/data/curiosidades.json` | `ContentPage` | Curiosidades |
| `assets/data/links.json` | `LinksPage` | Links |

## 2. Navegação simples

A navegação principal é feita com `Navigator.push` e `MaterialPageRoute`.

Exemplo utilizado na Home:

```dart
Navigator.push(
  context,
  MaterialPageRoute(builder: (_) => const EnredoScreen()),
);
```

O retorno é tratado pelo componente reutilizável `BackButtonBar`, que chama:

```dart
Navigator.of(context).maybePop();
```

### Fluxos implementados

- Home → Enredo
- Home → Elenco
- Home → Detalhes
- Home → Curiosidades
- Home → Links
- qualquer tela secundária → voltar para a tela anterior

## 3. Navegação com parâmetros — situação do projeto enviado

**Este requisito não está implementado no código atual do ZIP analisado.** A navegação existente apenas cria novas telas com construtores `const`, sem enviar um objeto ou outro dado para a próxima tela.

Isso deve ser corrigido antes da entrega final, porque o enunciado exige explicitamente uma navegação com parâmetros.

### Sugestão de implementação simples

A opção mais coerente com o projeto seria transformar um card de elenco em uma navegação para uma tela de detalhe do integrante, enviando o objeto `CastMember`.

Exemplo conceitual:

```dart
class CastDetailScreen extends StatelessWidget {
  final CastMember member;

  const CastDetailScreen({super.key, required this.member});

  @override
  Widget build(BuildContext context) {
    // Exibir member.actorName, member.character, member.bio etc.
  }
}
```

E, na navegação:

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (_) => CastDetailScreen(member: elenco[index]),
  ),
);
```

Assim, a tela seguinte recebe um **parâmetro real**, o objeto `CastMember`, e a exigência passa a ser atendida de forma alinhada à arquitetura orientada a objetos do aplicativo.

## 4. Navegação externa

A tela `LinksScreen` utiliza o pacote `url_launcher`.

O método `_openLink()`:

1. transforma a string em `Uri`;
2. verifica se a URL pode ser aberta com `canLaunchUrl`;
3. abre o endereço com `launchUrl` em `LaunchMode.externalApplication`;
4. apresenta um `SnackBar` quando a abertura não é possível.

Trecho essencial:

```dart
final uri = Uri.tryParse(url);
final ok = await canLaunchUrl(uri);
if (ok) {
  await launchUrl(uri, mode: LaunchMode.externalApplication);
}
```

Essa implementação atende diretamente ao requisito de **navegação externa (links web)**.

## 5. Listas geradas a partir de JSON

### Elenco

`ListView.separated` gera um card para cada item de `List<CastMember>`.

```dart
final elenco = snapshot.data ?? [];

return ListView.separated(
  itemCount: elenco.length,
  itemBuilder: (context, index) {
    return _CastCard(number: index + 1, member: elenco[index]);
  },
);
```

### Detalhes e Curiosidades

As duas telas percorrem `page.sections` e constroem automaticamente os blocos de conteúdo.

```dart
for (int i = 0; i < page.sections.length; i++) ...[
  _SectionBlock(section: page.sections[i]),
]
```

Dessa forma, acrescentar uma nova seção no JSON não exige criar um novo widget específico para ela.

### Links

A tela percorre `page.sections` e cada seção percorre sua lista de `LinkItem`.

## 6. Estados de carregamento e erro

As telas que dependem de JSON usam `FutureBuilder` e tratam três situações principais:

- carregamento → `CircularProgressIndicator`;
- erro → texto explicando que o conteúdo não pôde ser carregado;
- sucesso → construção da interface com os objetos retornados pelo JSON.

Isso evita que a interface tente acessar dados ainda não disponíveis.

## 7. Reutilização e componentização

O projeto reduz repetição por meio de widgets e classes reutilizáveis:

- `BackButtonBar` → botão de retorno;
- `SectionTitle` → títulos de seção;
- `BulletItem` → bullets;
- `DashedBorderBox` → moldura do Enredo;
- `_MenuCard` → itens do menu;
- `_CastCard` → cards do elenco;
- `_LinksSection` e `_LinkRow` → grupos e linhas de links.

## 8. Identidade visual e acessibilidade

A interface utiliza um tema centralizado em `app_theme.dart`, evitando a repetição da mesma paleta em todo o código.

Também existe um `Semantics` no botão de Links da Home, com a descrição “Abrir links e sites oficiais”, favorecendo a identificação do controle por tecnologias assistivas.

## 9. Telas

# tela-home
<img width="929" height="964" alt="image" src="https://github.com/user-attachments/assets/b58540e8-2188-4aeb-9dcd-4b73ef199ef3" />

# tela-enredo
<img width="928" height="959" alt="image" src="https://github.com/user-attachments/assets/97edf5bf-d935-45ce-98e9-9f01b5037676" />

# tela-elenco
<img width="926" height="968" alt="image" src="https://github.com/user-attachments/assets/6a710679-82cc-4636-805f-3fd95d392837" />

# tela-detalhes
<img width="924" height="961" alt="image" src="https://github.com/user-attachments/assets/57c50169-8d0e-4404-a67e-a97d1f9d6061" />

# tela-curiosidades
<img width="932" height="955" alt="image" src="https://github.com/user-attachments/assets/3db55e71-f108-4474-ae6b-544a82bf4de4" />

# tela-links
<img width="921" height="963" alt="image" src="https://github.com/user-attachments/assets/2b82b1b7-8a6d-467e-af8e-8cf6e8a1ea58" />

