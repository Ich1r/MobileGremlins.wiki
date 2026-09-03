# Envio pelo GitHub

Esta página descreve como o projeto deve ser organizado e enviado pelo GitHub.

## Controle de versão

O projeto deve estar em um repositório do GitHub contendo o código completo da aplicação e a documentação solicitada.

O controle de versão permite registrar as alterações feitas no projeto e manter uma cópia online para entrega.

## Arquivos importantes do projeto

Para o aplicativo mobile, o repositório deve conter:

- Código-fonte completo do aplicativo.
- Pasta `assets`.
- Arquivos JSON usados para carregar os dados.
- Imagens usadas no app.
- Arquivo `README.md`.
- Wiki do projeto separada em páginas.

## README do projeto

O `README.md` do repositório deve conter, nesta ordem:

- Nomes dos alunos.
- Identificação do tema do aplicativo.
- Sumário da Wiki.

## Passos gerais pelo Git Bash

Os comandos abaixo são um modelo para enviar o projeto. O endereço do repositório deve ser substituído pelo link criado no GitHub.

```bash
git init
git add .
git commit -m "Primeira versao do aplicativo Gremlins"
git branch -M main
git remote add origin LINK_DO_REPOSITORIO
git push -u origin main
```

## Wiki

A Wiki foi criada no GitHub para documentar:

- Dados do filme.
- Descrição do aplicativo.
- Protótipo e telas.
- Widgets usados em cada elemento visual.
- Classes, atributos e métodos associados aos elementos.
- Estrutura dos arquivos JSON.
- Referências e links utilizados.

O link de entrega da atividade pode ser o link da página inicial da Wiki.

