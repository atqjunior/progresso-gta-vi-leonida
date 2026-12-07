# Progresso GTA VI — Leonida

Rastreador de progresso de **Grand Theft Auto VI** em Leonida: missões principais e
opcionais, armas, veículos, animais e colecionáveis/locais/atividades do mapa.

## O que tem aqui

- **103 missões principais** em ordem, em 5 capítulos, e **13 missões opcionais**
- **190 armas** (67 padrão + 123 variantes únicas), com a localização das variantes
  únicas no mapa quando conhecida
- **294 veículos** com as regiões onde aparecem e a região de maior densidade
- **189 animais** com habitat aproximado por região
- **124 categorias de colecionáveis, locais e atividades** (4.129 marcadores no total),
  com distribuição por região verificada em 10 categorias
- Progresso salvo no navegador (localStorage): marque o que já fez e acompanhe a
  porcentagem geral

## Como usar

- **No navegador:** abra o arquivo `index.html` (funciona offline, sem servidor).
- **No GitHub Pages:** ative o Pages nas configurações do repositório (branch
  principal, pasta raiz) e acesse a página publicada.
- O progresso inicial já vem com as missões 1 e 3 marcadas como concluídas
  (Prologue e Gear Up), conforme o progresso do autor em 06/12/2026.

## Fonte dos dados

Mapa interativo da IGN de Leonida (https://www.ign.com/maps/gta-6/leonida) e guia
wiki da IGN de GTA VI, pesquisados em **05/12/2026**. O catálogo completo está em
`data.json`.

## Ressalvas

- A IGN afirma que a lista de armas ainda está em andamento ("Our weapons list is
  still in progress!") — nenhum total de armas é definitivo.
- As localizações de animais e veículos são **aproximadas por região**, a partir dos
  heatmaps do mapa da IGN. O mapa não desenha os limites das regiões nem exibe
  bairros ou áreas mais específicas, e não exibe coordenadas de nenhum marcador.
- A lista de missões opcionais está incompleta na fonte (a IGN marca
  "More Coming Soon").
- A distribuição por região de 114 das 124 categorias de colecionáveis ainda não
  foi verificada — essas categorias mostram apenas o total.
- As grafias seguem a tabela principal do guia da IGN (ex.: "Duke 1992"; o mapa
  grafa "1922" e a página de pistolas também usa "1922" em listas e títulos).

## Licença

MIT — veja `LICENSE`.
