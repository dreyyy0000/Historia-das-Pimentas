# 🌶️ HISTÓRIA DAS PIMENTAS
### Um arquivo digital sobre biodiversidade, memória e gastronomia brasileira.

Uma experiência editorial interativa que conecta história, botânica e cultura gastronômica por meio de tecnologias tridimensionais, narrativa visual e exploração digital.

<p align="center">

[![ACESSAR EXPERIÊNCIA](https://img.shields.io/badge/ACESSAR_EXPERIÊNCIA-183D2B?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dreyyy0000.github.io/Historia-das-Pimentas/)

[![Three.js](https://img.shields.io/badge/Three.js-3D_Rendering-black?style=flat-square&logo=threedotjs)](https://threejs.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=flat-square&logo=javascript&logoColor=222222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![WebGL](https://img.shields.io/badge/WebGL-Interactive_Experience-990000?style=flat-square)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API)
[![Vite](https://img.shields.io/badge/Vite-Development-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![GitHub Pages](https://img.shields.io/badge/Deployment-GitHub_Pages-222222?style=flat-square&logo=github)](https://pages.github.com/)

</p>

---

## 01. Visão geral

**História das Pimentas** é um projeto de exploração digital dedicado à trajetória das pimentas do gênero *Capsicum* no Brasil e à influência desses ingredientes na formação da identidade gastronômica nacional.

A experiência apresenta uma narrativa que atravessa diferentes períodos históricos, desde os conhecimentos tradicionais dos povos originários até a presença das pimentas nas cozinhas regionais e nos restaurantes contemporâneos.

O projeto foi concebido para transformar informações históricas e botânicas em uma experiência visual e interativa, integrando modelagem tridimensional, fotografia, animações e recursos gráficos desenvolvidos especialmente para a aplicação.

### Conceito central

> A tecnologia como ferramenta para explorar, preservar e compartilhar a memória cultural brasileira.

## 02. A experiência digital

A aplicação foi estruturada como uma narrativa contínua, dividida em nove momentos que conectam experimentação visual, conteúdo documental e exploração interativa.

### 01 — Malagueta & Tucupi

Uma abertura cinematográfica construída ao redor de uma garrafa tridimensional de molho.

A cena combina modelagem procedural, materiais físicos, iluminação dinâmica e shaders personalizados.

**Destaques técnicos:**
- Construção da garrafa com `LatheGeometry`.
- Vidro com `MeshPhysicalMaterial`.
- Reflexões com `RoomEnvironment`.
- Líquido com propriedades visuais personalizadas.
- Rótulo cilíndrico dinâmico.
- Partículas luminosas.
- Transição Liquid Wipe desenvolvida em GLSL.

A composição apresenta duas identidades visuais: Malagueta, com atmosfera escura e tons avermelhados, e Tucupi, com uma composição dourada.

### 02 — Raízes nativas

Uma exploração das origens sul-americanas das pimentas e de sua relação com os conhecimentos tradicionais dos povos originários.

Elementos botânicos são distribuídos em uma composição de paralaxe tridimensional e apresentam informações por meio de cartões interativos.

### 03 — Da aldeia à cozinha do Brasil

Um percurso narrativo que conecta tradições culinárias indígenas, influências culturais e a gastronomia de diferentes regiões brasileiras.

### 04 — Cultura do fogo

**Não é só picância. É memória.**

Uma composição editorial organizada em três eixos:

- Origem indígena.
- Fusão cultural.
- Presença nos restaurantes.

### 05 — Atlas das pimentas brasileiras

Um visualizador tridimensional dedicado a cinco variedades de pimentas.

| Variedade | Identificação botânica | Ardência apresentada |
|---|---|---:|
| Malagueta | *Capsicum frutescens* | 60.000–100.000 SHU |
| Dedo-de-Moça | *Capsicum baccatum* var. *pendulum* | 5.000–15.000 SHU |
| Biquinho | *Capsicum chinense* | 0–1.000 SHU |
| Cumari-do-Pará | *Capsicum chinense* | 30.000–50.000 SHU |
| Pimenta-de-Cheiro | *Capsicum chinense* | 10.000–25.000 SHU |

Os modelos são carregados em formato `.glb` e permitem:

- Rotação em 360 graus.
- Controle de aproximação.
- Exploração de diferentes ângulos.
- Centralização da visualização.
- Consulta a fichas informativas.

### 06 — Linha do tempo histórica

Uma narrativa cronológica dividida em quatro períodos:

| Período | Abordagem |
|---|---|
| Antes de 1500 | Conhecimentos e tradições indígenas |
| Século XVI | Registros históricos e o nome Malagueta |
| Séculos XVII–XIX | Influências culturais e tradições culinárias |
| Atualidade | Biodiversidade e gastronomia brasileira |

### 07 — Botânica & cultura

Uma coleção interativa de curiosidades sobre a capsaicina, a escala Scoville, a diversidade botânica e as tradições associadas às pimentas brasileiras.

### 08 — Molhos tradicionais do Brasil

Um dossiê gastronômico que apresenta cinco preparações regionais:

1. Tucupi com Murupi & Cumari.
2. Molho Lambão & Azeite de Pimenta.
3. Jiquitaia Ancestral.
4. Conserva Mineira na Cachaça ou no Óleo.
5. Molho à Campanha com Dedo-de-Moça.

Cada preparação apresenta contexto cultural, ingredientes e tradições de preparo.

### 09 — Caderno Botânico

Uma área de consulta complementar que reúne:

- Glossário de termos e técnicas tradicionais.
- Fontes históricas e documentais.
- Escala Scoville.
- Navegação entre os principais capítulos.

---

## 03. Engenharia e interatividade

A experiência utiliza recursos de renderização em tempo real para integrar os elementos tridimensionais à navegação editorial.

### Sistema 3D
- Renderização com Three.js.
- Modelagem procedural.
- Carregamento de objetos com `GLTFLoader`.
- Materiais físicos e reflexões.
- Iluminação de três pontos.
- Partículas e efeitos visuais.

### Sistema de animação
- Shaders personalizados em GLSL.
- Transições Liquid Wipe.
- Sincronização com `requestAnimationFrame`.
- Animações acionadas pela rolagem.
- Efeitos visuais controlados pelo cursor.

### Experiência de navegação
- Rolagem suave com Lenis.
- Barra de progresso de leitura.
- Revelação progressiva de conteúdo.
- Navegação por capítulos.
- Interações com modelos tridimensionais.

### Acessibilidade
- Navegação por teclado.
- Estados `focus-visible`.
- Atributos ARIA.
- Textos alternativos.
- Suporte a `prefers-reduced-motion`.

---

## 04. Tecnologias e ferramentas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Identidade visual e layouts |
| JavaScript ES Modules | Lógica e interatividade |
| Three.js 0.160.0 | Renderização tridimensional |
| WebGL | Aceleração gráfica |
| GLSL | Desenvolvimento de shaders |
| GLTFLoader | Carregamento de modelos 3D |
| Lenis 1.1.13 | Rolagem suave |
| Vite | Ambiente de desenvolvimento e build |
| Google Fonts | Sistema tipográfico |

### Bibliotecas e documentação

- [Three.js](https://threejs.org/)
- [Lenis](https://lenis.darkroom.engineering/)
- [Vite](https://vitejs.dev/)
- [MDN Web Docs](https://developer.mozilla.org/)

---

## 05. Arquitetura do projeto

A aplicação está organizada em uma estrutura que separa a página principal, os modelos tridimensionais e os recursos visuais.

```text
Historia-das-Pimentas/
│
├── index.html
├── README.md
├── .nojekyll
│
├── models/
│   ├── 01_malagueta.glb
│   ├── 02_dedo_de_moca.glb
│   ├── 03_pimenta_biquinho.glb
│   ├── 04_cumari_do_para.glb
│   └── 05_pimenta_de_cheiro.glb
│
└── src/
    └── assets/
        └── images/
            ├── brazilian_food_card_1796881378071.jpg
            ├── brazilian_ingredients_sheet_1796881379355.jpg
            ├── scenery_atlantic_coast_1796881378999.jpg
            ├── scenery_brazilian_kitchen_1796881380126.jpg
            ├── scenery_hero_botanical_1796881377884.jpg
            └── scenery_pepper_farm_1796881379016.jpg
```

---

## 06. Executar localmente

### Requisitos

- Python 3 ou Node.js.
- Navegador moderno com suporte a WebGL.
- Arquivos e diretórios originais do projeto.

Como a aplicação utiliza módulos JavaScript e carregamento assíncrono de modelos 3D, é necessário iniciar um servidor HTTP local.

### Opção 1 — Python

```bash
python -m http.server 3000
```

Acesse:

```text
http://localhost:3000
```

### Opção 2 — Node.js

```bash
npx serve . -l 3000
```

### Opção 3 — Vite

No ambiente de desenvolvimento com `package.json` e scripts configurados:

```bash
npm install
npm run dev
```

---

## 07. Publicação

O projeto possui uma versão publicada por meio do **GitHub Pages**.

### Acessar o projeto

[https://dreyyy0000.github.io/Historia-das-Pimentas/](https://dreyyy0000.github.io/Historia-das-Pimentas/)

Para publicar uma versão atualizada:

1. Envie os arquivos para a branch `main`.
2. Acesse as configurações do repositório.
3. Entre em `Settings → Pages`.
4. Selecione `Deploy from a branch`.
5. Escolha a branch `main` e a pasta `/(root)`.
6. Salve as configurações.

É importante manter os caminhos dos modelos e das imagens consistentes com a estrutura do repositório.

---

## 08. Demonstração em vídeo

Uma apresentação audiovisual pode complementar a experiência e mostrar os principais recursos da aplicação em funcionamento.

**Sugestão de conteúdo para a demonstração:**

- Abertura tridimensional.
- Transição entre Malagueta e Tucupi.
- Visualizador de pimentas em 360 graus.
- Navegação pelos capítulos históricos.
- Exploração dos molhos tradicionais.
- Encerramento com o Caderno Botânico.

> Para incorporar a gravação, hospede o vídeo no GitHub e adicione a URL gerada nesta seção. Não é necessário inserir um vídeo fictício ou um endereço que ainda não existe.

---

## 09. Pesquisa e referências

O conteúdo histórico e cultural do projeto considera as seguintes referências:

- **Gabriel Soares de Sousa (1587)** — *Tratado Descritivo do Brasil*.
- **Luís da Câmara Cascudo (1967)** — *História da Alimentação no Brasil*.
- **Embrapa Hortaliças** — Pesquisas sobre diversidade genética, cultivo e domesticação de espécies do gênero *Capsicum*.

As referências contribuem para a construção da narrativa histórica, botânica e gastronômica apresentada na aplicação.

---

## 10. Autoria

### DREY

Projeto idealizado e desenvolvido por **Drey**, com foco em desenvolvimento web, experiências digitais interativas e exploração de tecnologias tridimensionais.

[![Portfolio](https://img.shields.io/badge/PORTFÓLIO-CONHECER-183D2B?style=for-the-badge)](https://dreyyy0000.github.io/drey-portfolio/)
[![GitHub](https://img.shields.io/badge/GITHUB-REPOSITÓRIOS-24292F?style=for-the-badge&logo=github)](https://github.com/dreyyy0000)

---

<div align="center">

**HISTÓRIA DAS PIMENTAS**

*Biodiversidade, memória e cultura brasileira em uma experiência digital.*

[ACESSAR O PROJETO](https://dreyyy0000.github.io/Historia-das-Pimentas/)

</div>
