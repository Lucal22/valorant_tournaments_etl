# Valorant Tournaments ETL

Projeto de ETL para coleta, tratamento e armazenamento de dados de partidas profissionais de VALORANT. Os dados sao extraidos do VLR.gg, organizados em tabelas relacionais e exportados para CSV, permitindo analises no Power BI e em outras ferramentas.

## Visao geral

O fluxo do projeto percorre as seguintes etapas:

1. Consulta das paginas de campeonatos configuradas no notebook.
2. Identificacao das partidas com status `Completed`.
3. Extracao dos dados gerais das partidas, dos mapas e dos jogadores.
4. Normalizacao de nomes, abreviacoes, porcentagens e formatos numericos.
5. Evita a insercao de partidas ja presentes no banco SQLite.
6. Exportacao dos resultados para arquivos CSV e tabelas SQLite.

Atualmente, o notebook esta configurado para eventos da temporada 2025, incluindo VCT Stage 2, Champions, Esports World Cup e eventos complementares.

## Dados coletados

### Partidas

- Campeonato, fase e ano
- Data UTC
- Times participantes e vencedor
- Placar da serie
- Patch utilizado
- Picks e bans
- URL e identificador da partida

### Mapas e rounds

- Mapa e duracao
- Placar final de cada time
- Placar dos dois halves
- Vencedor do pistol em cada fase
- Side de ataque e defesa no inicio
- Condicoes de vitoria: eliminacao CT, eliminacao TR, defuse e spike

### Jogadores

- Nome, pais e time
- Agente utilizado
- Rating, ACS, kills, deaths e assists
- Diferenca de K/D e KAST
- ADR e percentual de headshots
- First kills, first deaths e diferenca de FK
- Estatisticas gerais, em ataque e em defesa

## Estrutura do projeto

```text
valorant_data_etl/
|-- src/
|   `-- ETL.ipynb             # Notebook principal de coleta e tratamento
|-- Analises/
|   `-- valorant_BI_analytics.pbix
|-- README.md
`-- .gitignore
```

Os arquivos gerados ficam fora da raiz deste repositorio por meio de caminhos relativos definidos no notebook:

```text
Dados/
|-- 2025/
|   |-- general_data.csv
|   |-- players_data.csv
|   `-- rounds_data.csv
`-- database/
    `-- valorantmatches.db
```

## Banco de dados SQLite

O schema de referencia esta em `Dados/database/valorantdb.py` e contem tres tabelas:

| Tabela | Conteudo |
|---|---|
| `general_match_data` | Dados gerais das partidas, campeonatos e picks/bans |
| `rounds_match_data` | Dados agregados por mapa e por round |
| `player_match_data` | Desempenho dos jogadores por partida e por mapa |

Para criar um banco vazio, execute o script a partir da pasta `Dados/database`:

```powershell
cd "..\Dados\database"
python valorantdb.py
```

O script utiliza o arquivo `valorantmatches.db` no diretorio atual.

## Dependencias

O projeto utiliza Python com as seguintes bibliotecas:

- `requests`
- `beautifulsoup4`
- `pandas`
- Jupyter ou VS Code com suporte a notebooks

Nao ha um arquivo de dependencias versionado. Em um ambiente Windows, a instalacao pode ser feita com:

```powershell
py -m pip install requests beautifulsoup4 pandas jupyter
```

Para manter as dependencias isoladas do sistema:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install requests beautifulsoup4 pandas jupyter
```

## Como executar

1. Clone o repositorio.
2. Crie ou ative um ambiente virtual Python.
3. Instale as dependencias.
4. Abra `src/ETL.ipynb` no VS Code, Jupyter Lab ou Jupyter Notebook.
5. Selecione o ambiente Python criado.
6. Ajuste a lista `VCT_URL_list` caso queira coletar outros eventos.
7. Execute todas as celulas na ordem.

Os caminhos relativos do notebook pressupoe que o projeto esta organizado dentro da estrutura historica `Data/Valorant`. Ao mover o repositorio, os destinos de CSV e SQLite podem precisar ser ajustados.

## Atualizando os eventos

Os campeonatos sao definidos em `VCT_URL_list`, no notebook `src/ETL.ipynb`. Cada item deve ser uma URL de partidas do VLR.gg no formato:

```text
https://www.vlr.gg/event/matches/{event_id}/{event-name}/?series_id=all
```

Voce tambem pode manter URLs especificas de fases usando o parametro `series_id`, quando necessario.

Antes de executar novamente, o notebook consulta a tabela `general_match_data` e remove da fila as URLs que ja foram armazenadas.

## Arquivos CSV

O notebook gera tres arquivos em `Dados/2025`:

- `general_data.csv`: uma linha por partida
- `players_data.csv`: uma linha por jogador em cada mapa/partida
- `rounds_data.csv`: uma linha por mapa com resultados agregados

Esses arquivos podem ser usados diretamente no Power BI. O projeto ja inclui o dashboard `Analises/valorant_BI_analytics.pbix`.

## Observacoes

- O projeto usa web scraping do HTML publico do VLR.gg; alteracoes na estrutura do site podem exigir ajustes no parser.
- O notebook usa `if_exists='append'` para enviar os dados ao SQLite.
- O banco nao deve ser recriado com `valorantdb.py` quando ele ja contiver dados.
- Respeite os limites do site e evite execucoes excessivas ou automatizadas.
- Os dados sao destinados a uso educacional e analitico.

## Fonte

Dados extraidos de [VLR.gg](https://www.vlr.gg/).