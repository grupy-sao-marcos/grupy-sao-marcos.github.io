# grupy-sao-marcos.github.io
Site do grupo de usuarios python de são marcos

## Escrevendo no blog

Para escrever para o nosso blog, é necessario fazer um fork desse projeto e escrever um `arquivo.md`, dentro da pasta 
`content/blog` é tente fazer um Pull Request para cada artigo que deseja enviar assim podemos aprovar um por vez de forma mais simples e evitar conflitos.

Evite nomes genericos nos seus artigos e seja bem claro na escrita.

Agradecemos a todos que puderem fazer revições e corrigirem os arquivos e por favor evitem ser exigentes demais.

## Planos de patrocínio

Os planos ficam em `content/planos/`, um arquivo Markdown por ano, todos com a
`Category: plano de patrocinio`. Eles **não aparecem** no blog nem na home: a listagem
de todos os planos é gerada em `/planos` a partir da página `content/pages/planos.md`.

Para criar o plano de um novo ano:

1. Copie o plano do ano anterior (`content/planos/plano-AAAA.md`) para o novo ano.
2. Atualize `Date`, `Modified`, `Slug`, `Ano`, `Periodo` e `Summary`.
3. Troque `Vigente: False` para `Vigente: True` no plano novo e volte para `False` no anterior
   (é esse campo que destaca o plano vigente em `/planos`).
4. Atualize os valores e benefícios na tabela.

Os PDFs antigos continuam em `theme/static/` e são vinculados pelo campo `PDF:` do plano
correspondente.

## Cota dos patrocinadores

Cada patrocinador pode declarar a sua cota no arquivo `content/patrocinadores/*.md`:

```
Cota: diamante
```

Valores aceitos: `diamante`, `ouro` ou `prata` (deixe o campo vazio `Cota:` para quem não
tem cota). A cota vira um selo colorido ao lado do logo na home e ordena os patrocinadores
diamante → ouro → prata. Somente patrocinadores Diamante também recebem a descrição da
empresa abaixo do logo.

## Contribuindo para o Site

Em todo o caso cuide para não desfazer o funcionamento ja existente. 
Desde ja a comunidade agradece toda e qualquer ajuda.
