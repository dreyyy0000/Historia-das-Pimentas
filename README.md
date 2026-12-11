# História das Pimentas

### Pimentas e molhos tradicionais do Brasil — uma experiência editorial em 3D

**História das Pimentas** é um acervo editorial interativo que explora a trajetória histórica, botânica e gastronômica das pimentas do gênero *Capsicum* no Brasil, além de apresentar molhos e preparos tradicionais presentes em diferentes regiões do país.

O projeto combina narrativa histórica, direção de arte inspirada na Mata Atlântica, modelos tridimensionais, fotografia gastronômica e recursos gráficos desenvolvidos com WebGL, Three.js e shaders GLSL.

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Experiência e conteúdo](#experiência-e-conteúdo)
- [Recursos interativos](#recursos-interativos)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Executar localmente](#executar-localmente)
- [Publicar no GitHub Pages](#publicar-no-github-pages)
- [Fontes e referências](#fontes-e-referências)
- [Autoria](#autoria)

---

## Sobre o projeto

Mais do que um catálogo de ingredientes, **História das Pimentas** propõe uma jornada pela relação entre biodiversidade, cultura e alimentação no Brasil. A experiência acompanha a presença das pimentas nas tradições dos povos originários e suas transformações ao longo dos séculos, considerando também as influências africanas e portuguesas na formação da culinária brasileira.

A identidade visual combina referências naturais e editoriais. A paleta utiliza tons profundos de verde — inspirados na Mata Atlântica —, acentos em vermelho-malagueta e dourado-tucupi, além de superfícies claras que favorecem a leitura dos capítulos históricos.

| Elemento | Direção visual |
| --- | --- |
| Verde-floresta | `#0B1410` e `#10251B` |
| Vermelho-malagueta | `#EE5B42` |
| Dourado-tucupi | `#E6AF42` |
| Papel-alabastro | `#FAF7F0` |
| Calcário quente | `#F1EAE0` |

## Experiência e conteúdo

A navegação é organizada em nove momentos principais, conectados por uma narrativa contínua. A abertura utiliza uma cena 3D em tela cheia; os capítulos seguintes aprofundam os aspectos botânicos, históricos e gastronômicos do tema.

### 1. Abertura 3D — Malagueta & Tucupi

A experiência começa com uma garrafa tridimensional criada proceduralmente com `LatheGeometry`, materiais físicos e ambiente de reflexão. O conteúdo apresenta duas identidades visuais:

- **Malagueta:** atmosfera botânica escura e líquido em tonalidade vermelho-brasa.
- **Tucupi:** composição dourada, inspirada na cor do ingrediente.

Uma transição visual em GLSL (*Liquid Wipe*) alterna entre os dois estados. Partículas luminosas, iluminação orbital e elementos reativos à rolagem complementam a cena.

### 2. Raízes nativas — Nasce no Brasil e marca

Capítulo dedicado às origens sul-americanas das pimentas e à relação histórica desses ingredientes com os povos originários. Ingredientes distribuídos em paralaxe 3D podem ser selecionados para revelar informações botânicas.

### 3. Da aldeia à cozinha do Brasil

Uma narrativa visual conecta técnicas e tradições culinárias indígenas às cozinhas regionais da Bahia, de Minas Gerais e de outros cenários gastronômicos brasileiros. O capítulo também oferece acesso ao conteúdo sobre molhos tradicionais.

### 4. Cultura do fogo — Não é só picância. É memória.

A seção sintetiza a abordagem cultural do projeto em três eixos: **Origem Indígena**, **Fusão Cultural** e **Nos Restaurantes**. A transição da cena principal prepara a entrada na galeria botânica tridimensional.

### 5. Capítulo 01 — Cinco pimentas brasileiras em 3D

Um visualizador dedicado apresenta cinco modelos anatômicos em formato `.glb`, com iluminação de estúdio, partículas e sombra sincronizada.

| Pimenta | Identificação botânica | Ardência apresentada no projeto |
| --- | --- | ---: |
| Malagueta | *Capsicum frutescens* | 60.000–100.000 SHU |
| Dedo-de-Moça | *Capsicum baccatum* var. *pendulum* | 5.000–15.000 SHU |
| Pimenta Biquinho | *Capsicum chinense* | 0–1.000 SHU |
| Cumari-do-Pará | *Capsicum chinense* | 30.000–50.000 SHU |
| Pimenta-de-Cheiro | *Capsicum chinense* | 10.000–25.000 SHU |

O visitante pode girar os modelos em 360°, aproximar ou afastar a visualização e consultar fichas com informações sobre espécie, origem, ardência e presença na gastronomia brasileira.

### 6. Capítulo 02 — Linha do tempo histórica

Quatro períodos organizam a narrativa histórica e suas referências documentais:

- **Antes de 1500 — Ky'ynha & sabedoria indígena:** cultivo pré-colombiano e referências à farinha *jiquitaia* do Alto Rio Negro.
- **Século XVI — O mistério do nome “malagueta”:** crônicas de Gabriel Soares de Sousa e circulação de nomes nas rotas atlânticas.
- **Séculos XVII a XIX — Dendê, cachaça & fogão a lenha:** encontros culturais e tradições de preparo e conservação.
- **Restaurantes hoje — Biodiversidade na mesa brasileira:** diversidade de espécies e sua relação com ecossistemas como a Mata Atlântica e o Cerrado.

### 7. Capítulo 03 — Curiosidades: botânica & cultura

Uma seção interativa em formato de acordeão reúne explicações sobre temas como:

- A ação da capsaicina e sua interação com o receptor `TRPV1`.
- A presença da Dedo-de-Moça em preparos associados à pimenta calabresa.
- O uso histórico da expressão “pimentas da terra” em registros coloniais.
- A seleção da Pimenta Biquinho, conhecida por seu aroma e baixa ardência.

### 8. Capítulo 04 — Molhos tradicionais nos restaurantes do Brasil

Um dossiê gastronômico apresenta cinco preparos associados a diferentes regiões e tradições culinárias:

1. **Tucupi com Murupi & Cumari** — Pará e Amazonas.
2. **Molho Lambão & Azeite de Pimenta** — Bahia e Recôncavo.
3. **Jiquitaia Ancestral** — Alto Rio Negro, com referências aos povos Baniwa e Tukano.
4. **Conserva Mineira na Cachaça ou no Óleo** — Minas Gerais e interior.
5. **Molho à Campanha com Dedo-de-Moça** — Rio de Janeiro, São Paulo e Sul.

Cada item apresenta contexto cultural, história do preparo, ingredientes tradicionais e exemplos de pratos com os quais costuma ser servido.

### 9. Capítulo 05 — Encerramento e caderno botânico

O encerramento reúne uma síntese do acervo e atalhos para retornar ao início ou explorar novamente o visualizador 3D.

O **Caderno Botânico**, acessível pelo botão `ACERVO` e pelos links do rodapé, funciona como uma gaveta lateral com três áreas de consulta:

- **Glossário:** termos de origem indígena e técnicas culinárias, como *ky'ynha* e *moquém*.
- **Fontes reais:** referências utilizadas na construção do conteúdo.
- **Escala Scoville:** consulta à escala de ardência apresentada no projeto.

Uma barra flutuante inferior oferece acesso rápido à alternância Malagueta/Tucupi, ao giro da garrafa e à navegação entre capítulos.

## Recursos interativos

- **Navegação guiada pela rolagem:** indicador de progresso fixo no topo e rolagem suave com Lenis.
- **Animações de entrada:** revelação progressiva dos conteúdos com `IntersectionObserver`.
- **Interações com o cursor:** efeitos de iluminação e realce em cartões interativos.
- **Visualização 3D:** rotação dos modelos, controle de aproximação e centralização do ângulo.
- **Transições em GLSL:** efeitos visuais personalizados para conectar as cenas.
- **Acessibilidade:** suporte a `prefers-reduced-motion`, navegação por teclado, estados `focus-visible`, atributos ARIA e textos alternativos.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| HTML5, CSS3 e JavaScript (ES Modules) | Estrutura, estilos e lógica da aplicação. |
| [Three.js `v0.160.0`](https://threejs.org/) | Renderização 3D, materiais, ambiente e cenas. |
| `GLTFLoader` | Carregamento dos modelos tridimensionais `.glb`. |
| GLSL / `ShaderMaterial` | Shaders e transições visuais personalizadas. |
| [Lenis `v1.1.13`](https://lenis.darkroom.engineering/) | Rolagem suave sincronizada com a animação. |
| [Vite](https://vitejs.dev/) | Servidor de desenvolvimento e empacotamento. |
| Google Fonts | Tipografia com Anton, Newsreader e Archivo Narrow. |

## Estrutura do projeto

Estrutura do pacote preparado para publicação estática:

```text
.
├── index.html                  # Aplicação, estilos, shaders e cenas 3D
├── README.md                   # Documentação do projeto
├── .nojekyll                   # Desativa o processamento Jekyll no Pages
├── models/                     # Modelos 3D das cinco pimentas
│   ├── 01_malagueta.glb
│   ├── 02_dedo_de_moca.glb
│   ├── 03_pimenta_biquinho.glb
│   ├── 04_cumari_do_para.glb
│   └── 05_pimenta_de_cheiro.glb
└── src/
    └── assets/
        └── images/             # Fotografias e imagens utilizadas no site
            ├── brazilian_food_card_1796881378071.jpg
            ├── brazilian_ingredients_sheet_1796881379355.jpg
            ├── scenery_atlantic_coast_1796881378999.jpg
            ├── scenery_brazilian_kitchen_1796881380126.jpg
            ├── scenery_hero_botanical_1796881377884.jpg
            └── scenery_pepper_farm_1796881379016.jpg
```

## Executar localmente

> **Importante:** como o projeto utiliza módulos JavaScript, shaders e carregamento assíncrono de arquivos `.glb`, não abra o `index.html` diretamente pelo protocolo `file://`. Inicie um servidor HTTP local.

### Opção 1 — Servidor estático

Com Python 3:

```bash
python -m http.server 3000
```

Ou com Node.js:

```bash
npx serve . -l 3000
```

Em seguida, acesse [http://localhost:3000](http://localhost:3000) no navegador.

### Opção 2 — Ambiente de desenvolvimento com Vite

No repositório de desenvolvimento, com Node.js instalado e os scripts do Vite configurados no `package.json`, execute:

```bash
npm install
npm run dev
```

O terminal informará o endereço local disponibilizado pelo Vite.

## Publicar no GitHub Pages

Para publicar o pacote estático diretamente pelo GitHub Pages:

1. Crie um repositório no GitHub, por exemplo, `historia-das-pimentas`.
2. Envie para a branch `main` os arquivos `index.html`, `models/`, `src/`, `.nojekyll` e `README.md`.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta **`/(root)`**.
6. Clique em **Save**.

Após a publicação, o GitHub Pages disponibilizará o site em um endereço no formato:

```text
https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
```

**Atenção:** confira se os caminhos dos modelos e das imagens no código correspondem à estrutura enviada ao repositório. Em hospedagem, diferenças entre letras maiúsculas e minúsculas nos nomes dos arquivos podem impedir o carregamento dos recursos.

## Fontes e referências

As referências indicadas no projeto incluem:

- **Gabriel Soares de Sousa (1587).** *Tratado Descritivo do Brasil* — registro colonial sobre as chamadas “pimentas da terra” e seu cultivo na Bahia.
- **Luís da Câmara Cascudo (1967).** *História da Alimentação no Brasil* — estudo sobre a formação indígena, africana e portuguesa da culinária brasileira.
- **Embrapa Hortaliças.** Pesquisas sobre diversidade genética, cultivo e domesticação de espécies do gênero *Capsicum* no Brasil.

## Autoria

Projeto idealizado e desenvolvido por **[Drey](https://dreyyy0000.github.io/drey-portfolio/)**.

---

<p align="center">
  <strong>História das Pimentas</strong><br />
  <em>Uma experiência interativa sobre biodiversidade, memória e cultura gastronômica brasileira.</em>
</p>
