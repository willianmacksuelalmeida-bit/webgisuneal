# WebGIS UNEAL – Campi da Universidade Estadual de Alagoas

WebGIS feito com [Leaflet](https://leafletjs.com) para mostrar a localização, os cursos, a história e o alcance territorial dos campi da **Universidade Estadual de Alagoas (UNEAL)**.

## Funcionalidades

- **Mapa** com os 7 campi (Arapiraca, Santana do Ipanema, Palmeira dos Índios, São Miguel dos Campos, União dos Palmares, Maceió e Porto Calvo), o limite de Alagoas e os 102 municípios.
- **Card do campus**, aberto ao clicar no ponto: foto, endereço, telefone, cursos com turno e vagas, histórico da unidade, link "Como chegar" e página oficial. Ao afastar o zoom, o card encolhe.
- **Três mapas base** (Ruas, Satélite e Topográfico com relevo sombreado), todos da Esri e sem chave de acesso. Se o servidor principal falhar, o mapa troca sozinho para um servidor reserva.
- **Menu:** Início, Mapa, Campi, Cidades, Cursos e Análises, mais o botão **Conheça a Uneal**, com a história da universidade em ordem cronológica, de 1970 a 2026.
- **Análises territoriais:**
  1. Área de influência de cada campus (população, jovens de 18 a 24 anos e vagas por mil jovens).
  2. Distância até o campus mais próximo e raios de 30, 60 e 90 km.
  3. Universitários que estudam fora do município (IBGE, Censo 2022).
  4. Fluxos de estudantes: estimados pelo Censo, documentados em notícias e atos oficiais, ou importados de um CSV de matrículas.
  5. Acesso a um curso: distância de cada município ao campus mais próximo que oferece o curso.

## Estrutura

O WebGIS inteiro está em um único arquivo, o **`index.html`**. Dentro dele estão o Leaflet 1.9.4, os limites de Alagoas e dos municípios (IBGE), os indicadores do Censo 2022, a logo e as fotos dos campi.

```
webgis-uneal/
├── index.html   o WebGIS completo
└── README.md    esta descrição
```

Só os mapas base e a fonte Montserrat são carregados da internet.

## Como rodar no computador

Abra o `index.html` com dois cliques no navegador. Não é preciso servidor.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `webgis-uneal`).
2. Envie o `index.html` e o `README.md` para a raiz do repositório. Pelo site, use **Add file → Upload files**.
3. No repositório, abra **Settings → Pages**. Em **Source**, escolha **Deploy from a branch**, depois a branch `main` e a pasta `/ (root)`, e clique em **Save**.
4. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/webgis-uneal/`.

## Como atualizar o conteúdo

Abra o `index.html` em um editor de código, como o VS Code, e procure pelos nomes abaixo:

- **Cursos, vagas, endereços, telefones e coordenadas:** a lista `const CAMPI`.
- **Linha do tempo (Conheça a Uneal):** a lista `const HISTORIA`.
- **Fontes exibidas no painel Sobre:** a lista `const FONTES`.
- **Fluxos reais de estudantes:** não exige editar o arquivo. Na análise 4, carregue um CSV com as colunas `municipio;campus;alunos`. O município pode vir pelo nome ou pelo código IBGE, e o campus de I a VII.

As fotos dos campi estão gravadas dentro do arquivo, no formato base64. Para trocar uma foto, é mais simples me pedir uma nova versão.

## Fontes dos dados

- **UNEAL:** portal oficial ([uneal.edu.br](https://www.uneal.edu.br)), com a página institucional, as páginas dos Campi I a VII e as fotos.
- **Vagas:** Sisu 2026 (Ascom Uneal / TNH1) e Edital 40/2026 (Campus VII).
- **IBGE:** malha municipal de Alagoas, via [geodata-br](https://github.com/tbrugz/geodata-br). Censo 2022, tabelas 4709 (população), 9514 (idade) e 10324 (local de estudo, resultados preliminares da amostra).
- **Sedes municipais:** [municipios-brasileiros](https://github.com/kelvins/municipios-brasileiros), base IBGE.
- **Notícias da linha do tempo:** Agência Alagoas, TNH1 e Tribuna do Sertão. A lista completa está no painel **Sobre** do WebGIS.
- **Logo:** “Logo Uneal Atualizada.png”, de Uneal, no Wikimedia Commons (CC BY-SA 3.0).
- **Mapas base:** Esri (World Street Map, World Imagery e World Shaded Relief).

### Observações

- O IBGE não informa em qual instituição cada universitário estuda, e a UNEAL não publica a origem dos alunos por município. Por isso as análises de alcance e de fluxo são estimativas por proximidade em linha reta.
- O endereço do Campus IV no portal ainda é o da Praça Nossa Senhora dos Prazeres. O ponto no mapa segue o cadastro do campus no Google Maps, depois da entrega do novo prédio em setembro de 2026.

## Desenvolvedor

**Willian Macksuel Almeida Melo**
Graduado em Geografia – UNEAL
Mestre em Geografia – UFS
