# Capacidades Institucionais para a Gestão Ambiental Costeira (Nordeste)

Este projeto consiste em um painel web interativo (WebGIS) usando Leaflet, Chart.js e OpenStreetMap/Google Satélite.

> **Origem dos dados:** Os dados apresentados neste painel são resultados obtidos no projeto **"PARTICIPAÇÃO E GOVERNANÇA AMBIENTAL MUNICIPAL: territórios costeiros"**, vinculado à Coordenação Geral do Centro de Estudos de Cultura, Identidade e Memória (Cecim), da Diretoria de Pesquisas Sociais, da Fundação Joaquim Nabuco Fundaj), coordenado por **Beatriz Mesquita Pedrosa Ferreira** (Dipes/Cecim) e **Verônica Soares Fernandes** (Dipes/Cecim). O projeto foi aprovado pela resolução do Conselho Diretor (Condir) N° 432, de 28 de outubro de 2021.
>
> **Objetivo do projeto:** *"Compreender o processo de construção da agenda ambiental e da correspondente estrutura de gestão nos municípios costeiros do Nordeste, mecanismos de controle social e participação, identificando demandas de formação relacionadas à políticas ambientais."*

## Arquivos
- `index.html`: interface do WebGIS, filtros territoriais, indicadores, gráficos, ranking e perfil detalhado por município.
- `PART_GOVER_AMBIENTAL.geojson`: base geoespacial dos municípios costeiros com as pontuações de Capacidade Técnico-Administrativa (CTA) e Participação, Cooperação e Articulação (CPR).
- `repositorio.html`: página complementar para acesso e download dos dados originais (referenciada no menu superior).

## Como publicar
1. Acesse o repositório `participa_governa_ambiental_nordeste` no GitHub (`https://github.com/SEU-USUARIO/participa_governa_ambiental_nordeste`).
2. Deixe o repositório como **Public** (ou verifique as condições do seu plano/organização para GitHub Pages privado).
3. Envie `index.html`, `Consolidado.geojson` e `repositorio.html` para a raiz do repositório. Todos os arquivos precisam ficar no mesmo nível.
4. No repositório, abra **Settings → Pages**.
5. Em **Build and deployment**, selecione **Deploy from a branch**.
6. Em **Branch**, selecione `main` e a pasta `/ (root)`; clique em **Save**.
7. Aguarde a publicação. O endereço será: `https://SEU-USUARIO.github.io/participa_governa_ambiental_nordeste/`

## Recursos incluídos
- Mapa temático interativo com classificação por quantis, intervalos iguais ou escala contínua (e isolamento de classes ao clicar na legenda ou no gráfico).
- Filtros por Estado (UF), Região Geográfica Intermediária, Região Geográfica Imediata e busca por município.
- Indicadores gerais (CTA e CPR), componentes (RH, Instrumentos, Cofinanciamento, OEM, Participação, Cooperação, Articulação) e quesitos individuais.
- Visualização por pontuação (%), pontos absolutos e percentuais de respostas (*Não*, *Não sabe* e *Sem resposta*).
- Painel lateral com distribuição estatística, ranking dinâmico e ficha detalhada de cada município.
- Exportação dos municípios filtrados em CSV, alternância de mapa-base (OpenStreetMap / Google Satélite) e tema claro/escuro.

## Equipe

Coordenação: Beatriz Mesquita Pedrosa Ferreira e Verônica Soares Fernandes
Pesquisadores: Edneida Rabêlo Cavalcanti (Fundaj) · Maira Egito Alves de Lima (IFAL) · Simone Ferreira Teixeira (UPE) · Larissa Rodrigues de Menezes (Fundaj) · Murilo Noli da Fonseca (Fundaj)
Design: Murilo Noli da Fonseca

Citação
FONSECA, Murilo Noli et al. Participação e governança ambiental municipal em territórios costeiros na região Nordeste do Brasil. Versão 5. DOI: . Recife: Cecim/Cedist/DIPES, 2026. Disponível em: https://geomnf.github.io/participa_governa_ambiental_nordeste/index.html.

Responsabilidade
Projeto "Participação e governança ambiental municipal em territórios costeiros na região Nordeste do Brasil" (Cecim, Cedist/Fundaj). Contato: ambiental@fundaj.gov.br

## Observações
- O painel carrega bibliotecas externas (Leaflet, Chart.js e fontes) e mapas-base via internet; é necessária conexão ativa.
- O repositório público torna o GeoJSON e seus atributos acessíveis publicamente. Verifique se os dados podem ser divulgados antes de publicar.
- Para testar localmente antes de subir ao GitHub, abra a pasta usando um servidor local (ex.: `python -m http.server`), pois navegadores bloqueiam a leitura direta do `.geojson` via `file://`.
