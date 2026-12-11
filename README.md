 <div align="center">

# HISTÓRIA DAS PIMENTAS

### A HERANÇA BOTÂNICA E GASTRONÔMICA DO BRASIL

**Um arquivo digital interativo sobre biodiversidade, história e cultura alimentar brasileira.**

<br />

<img src="https://img.shields.io/badge/EXPERIENCE-INTERACTIVE_3D-183D2B?style=for-the-badge" />
<img src="https://img.shields.io/badge/RENDERING-WEBGL-EE5B42?style=for-the-badge" />
<img src="https://img.shields.io/badge/ENGINE-THREE.JS-252525?style=for-the-badge&logo=threedotjs" />
<img src="https://img.shields.io/badge/BUILT_WITH-JAVASCRIPT-F7DF1E?style=for-the-badge&logo=javascript&logoColor=222222" />

<br />

[PORTFÓLIO](https://dreyyy0000.github.io/drey-portfolio/) · [GITHUB](https://github.com/dreyyy0000)

</div>

---

<div align="center">

**01 / PROJECT OVERVIEW**

*Uma experiência que conecta natureza, memória e tecnologia.*

</div>

## ◈ Sobre o projeto

**História das Pimentas** é uma experiência digital imersiva que investiga a trajetória histórica, botânica e gastronômica das pimentas do gênero *Capsicum* no Brasil.

Desenvolvido com tecnologias de renderização tridimensional e recursos visuais personalizados, o projeto transforma um conteúdo histórico e cultural em uma experiência navegável, interativa e visualmente envolvente.

A proposta vai além de apresentar informações: busca construir uma narrativa que conecta as tradições dos povos originários, as influências culturais africanas e portuguesas e a presença das pimentas na gastronomia brasileira contemporânea.

O resultado é um acervo digital que combina:

- Modelagem e visualização tridimensional em tempo real.
- Narrativa histórica organizada em capítulos.
- Pesquisa botânica e gastronômica.
- Fotografia e composição visual editorial.
- Interações personalizadas e animações WebGL.
- Experiência de navegação orientada pela rolagem.

---

## ◈ Identidade visual

A direção de arte foi desenvolvida a partir de referências da biodiversidade brasileira, especialmente da Mata Atlântica e de elementos presentes na cultura gastronômica nacional.

| Elemento | Cor | Código |
|:--|:--|:--|
| Forest Green | Verde-floresta | `#0B1410` |
| Deep Botanical | Verde profundo | `#10251B` |
| Malagueta | Vermelho intenso | `#EE5B42` |
| Tucupi | Dourado açafrão | `#E6AF42` |
| Alabaster | Papel claro | `#FAF7F0` |
| Warm Limestone | Calcário quente | `#F1EAE0` |

A tipografia também segue uma proposta editorial:

- **Anton:** títulos de impacto e chamadas principais.
- **Newsreader:** textos narrativos e conteúdo histórico.
- **Archivo Narrow:** metadados, índices e informações complementares.

---

<div align="center">

**02 / THE EXPERIENCE**

*Uma narrativa dividida em nove momentos.*

</div>

## ◈ Experiência e estrutura narrativa

### 01 — Abertura: Malagueta & Tucupi

A experiência começa com uma cena tridimensional em tela cheia, protagonizada por uma garrafa de molho modelada proceduralmente.

A composição utiliza:

- `LatheGeometry` para construção da garrafa.
- `MeshPhysicalMaterial` para propriedades físicas do vidro.
- `RoomEnvironment` para iluminação e reflexões.
- Shader GLSL personalizado para a transição Liquid Wipe.
- Partículas luminosas e iluminação orbital.
- Rótulo cilíndrico dinâmico e tampa de cera esculpida.

A cena apresenta duas identidades:

**MALAGUETA** — atmosfera botânica escura, com líquido vermelho-brasa.

**TUCUPI** — composição dourada, inspirada nas características visuais do ingrediente amazônico.

A transição entre os dois estados acontece automaticamente após períodos de inatividade ou por interação do visitante.

### 02 — Raízes nativas

Uma exploração das origens sul-americanas das pimentas e de sua relação com os conhecimentos tradicionais dos povos originários.

Ingredientes flutuantes são distribuídos em uma composição de paralaxe tridimensional. Ao selecionar cada elemento, o visitante encontra informações botânicas em cartões interativos.

### 03 — Da aldeia à cozinha do Brasil

Uma narrativa visual sobre a passagem das tradições culinárias indígenas para diferentes contextos gastronômicos brasileiros.

O capítulo conecta referências do moquém amazônico às cozinhas da Bahia, de Minas Gerais e aos restaurantes contemporâneos.

### 04 — Cultura do fogo

**Não é só picância. É memória.**

Uma síntese cultural organizada em três pilares:

- Origem Indígena.
- Fusão Cultural.
- Nos Restaurantes.

A garrafa principal realiza uma transição gradual, preparando o cenário para a experiência botânica.

### 05 — Atlas das pimentas brasileiras

Um estúdio tridimensional dedicado a cinco variedades de pimentas presentes no projeto.

| Espécie apresentada | Identificação botânica | Ardência |
|:--|:--|--:|
| Malagueta | *Capsicum frutescens* | 60.000–100.000 SHU |
| Dedo-de-Moça | *Capsicum baccatum* var. *pendulum* | 5.000–15.000 SHU |
| Biquinho | *Capsicum chinense* | 0–1.000 SHU |
| Cumari-do-Pará | *Capsicum chinense* | 30.000–50.000 SHU |
| Pimenta-de-Cheiro | *Capsicum chinense* | 10.000–25.000 SHU |

Cada variedade possui um modelo tridimensional próprio em formato `.glb`.

O visitante pode:

- Rotacionar os modelos em 360°.
- Aproximar e afastar a visualização.
- Centralizar o ângulo de observação.
- Consultar fichas botânicas.
- Conhecer informações sobre origem, espécie e ardência.

A renderização utiliza `GLTFLoader`, iluminação de três pontos, reflexos especulares, partículas e sombras sincronizadas.

### 06 — Linha do tempo histórica

Uma jornada cronológica dividida em quatro períodos:

| Período | Tema |
|:--|:--|
| Antes de 1500 | Ky'ynha e sabedoria indígena |
| Século XVI | O mistério do nome Malagueta |
| Séculos XVII–XIX | Dendê, cachaça e fogão a lenha |
| Atualidade | Biodiversidade na gastronomia brasileira |

O capítulo combina fotografia documental, registros históricos e notas de curiosidade.

### 07 — Botânica & cultura

Um acervo de curiosidades apresentado em formato de acordeão interativo.

Entre os temas explorados estão:

- A interação da capsaicina com o receptor `TRPV1`.
- A relação entre a Dedo-de-Moça e a pimenta calabresa.
- A expressão histórica “pimentas da terra”.
- A seleção da Pimenta Biquinho e suas características.

### 08 — Molhos tradicionais do Brasil

Um dossiê gastronômico que apresenta cinco preparos associados a diferentes tradições regionais:

1. Tucupi com Murupi & Cumari — Pará e Amazonas.
2. Molho Lambão & Azeite de Pimenta — Bahia e Recôncavo.
3. Jiquitaia Ancestral — Alto Rio Negro.
4. Conserva Mineira na Cachaça ou no Óleo — Minas Gerais.
5. Molho à Campanha com Dedo-de-Moça — Rio de Janeiro, São Paulo e Sul.

Cada preparação apresenta seus ingredientes tradicionais, contexto cultural, história e presença na gastronomia.

### 09 — Encerramento e Caderno Botânico

O último momento reúne uma síntese da experiência e oferece acesso rápido aos principais conteúdos.

O Caderno Botânico funciona como uma gaveta lateral de consulta, com três categorias:

- **Glossário:** termos de origem indígena e técnicas tradicionais.
- **Fontes reais:** referências históricas e documentais.
- **Escala Scoville:** consulta às faixas de ardência apresentadas.

Uma barra flutuante inferior oferece navegação entre capítulos, alternância entre Malagueta e Tucupi e controle de rotação da garrafa.

---

<div align="center">

**03 / INTERACTION & ENGINEERING**

*Tecnologia aplicada à experiência visual.*

</div>

## ◈ Engenharia e recursos interativos

### Renderização tridimensional

A experiência utiliza Three.js para construir e renderizar cenas 3D diretamente no navegador.

Os principais recursos incluem:

- Modelagem procedural.
- Carregamento de modelos GLB.
- Materiais físicos e reflexões.
- Iluminação dinâmica.
- Partículas com shaders.
- Composições tridimensionais integradas à narrativa.

### Shaders personalizados

Os efeitos desenvolvidos com GLSL permitem criar transições visuais próprias, especialmente a transição Liquid Wipe utilizada na alternância entre Malagueta e Tucupi.

### Navegação e animações

- Lenis para rolagem suave.
- `requestAnimationFrame` para sincronização das animações.
- `IntersectionObserver` para revelação progressiva de conteúdos.
- Efeitos de iluminação controlados pelo cursor.
- Barra de progresso sincronizada com a rolagem.
- Transições entre os capítulos.

### Acessibilidade

A experiência também contempla:

- Navegação por teclado.
- Estados visuais `focus-visible`.
- Atributos ARIA.
- Textos alternativos descritivos.
- Suporte a `prefers-reduced-motion`.

---

## ◈ Stack tecnológica

| Tecnologia | Responsabilidade |
|:--|:--|
| HTML5 | Estrutura da aplicação |
| CSS3 | Identidade visual e composição |
| JavaScript ES Modules | Lógica e interatividade |
| Three.js 0.160.0 | Renderização tridimensional |
| GLSL | Shaders personalizados |
| GLTFLoader | Carregamento de modelos 3D |
| MeshPhysicalMaterial | Materiais físicos |
| Lenis 1.1.13 | Rolagem suave |
| Vite | Desenvolvimento e build |
| Google Fonts | Sistema tipográfico |

**Principais bibliotecas e documentação:**

- [Three.js](https://threejs.org/)
- [Lenis](https://lenis.darkroom.engineering/)
- [Vite](https://vitejs.dev/)

---

<div align="center">

**04 / PROJECT STRUCTURE**

*Organização dos arquivos e recursos.*

</div>

## ◈ Arquitetura de arquivos

```text
historia-das-pimentas/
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

O pacote estático concentra a aplicação principal no `index.html`, enquanto os modelos tridimensionais e os recursos visuais ficam organizados em diretórios próprios.

---

<div align="center">

**05 / LOCAL DEVELOPMENT**

*Como executar a experiência.*

</div>

## ◈ Executar localmente

Como o projeto utiliza módulos ES, shaders e carregamento assíncrono de modelos `.glb`, é necessário executar a aplicação por meio de um servidor HTTP local.

### Requisitos

- Navegador moderno com suporte a WebGL.
- Python 3 ou Node.js.
- Arquivos e diretórios do projeto preservados.

### Método 01 — Python

Na raiz do projeto, execute:

```bash
python -m http.server 3000
```

Acesse:

```text
http://localhost:3000
```

### Método 02 — Node.js

```bash
npx serve . -l 3000
```

### Método 03 — Vite

No ambiente de desenvolvimento que contém o `package.json` e os scripts correspondentes:

```bash
npm install
npm run dev
```

O Vite informará o endereço local de acesso no terminal.

---

## ◈ Publicação — GitHub Pages

Para disponibilizar a versão estática:

1. Crie um repositório no GitHub.
2. Envie os arquivos do projeto para a branch `main`.
3. Acesse `Settings` → `Pages`.
4. Em `Build and deployment`, selecione `Deploy from a branch`.
5. Escolha `main` e a pasta `/(root)`.
6. Salve as configurações.

O endereço de publicação seguirá o formato:

```text
https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/
```

**Importante:** verifique os caminhos relativos de todos os modelos e arquivos de imagem. O GitHub Pages diferencia letras maiúsculas e minúsculas nos nomes dos arquivos.

---

<div align="center">

**06 / HISTORICAL REFERENCES**

*O conteúdo como patrimônio cultural.*

</div>

## ◈ Fontes e referências

O conteúdo histórico e botânico tem como referências:

- **Gabriel Soares de Sousa (1587)** — *Tratado Descritivo do Brasil*. Registros coloniais sobre as pimentas cultivadas no território brasileiro.
- **Luís da Câmara Cascudo (1967)** — *História da Alimentação no Brasil*. Formação histórica e cultural da culinária brasileira.
- **Embrapa Hortaliças** — Pesquisas sobre diversidade genética, cultivo e domesticação de espécies do gênero *Capsicum*.

As referências servem como base para a organização do conteúdo histórico, cultural e botânico apresentado na experiência.

---

<div align="center">

**07 / AUTHORSHIP**

*Concepção, desenvolvimento e identidade digital.*

# DREY

**Desenvolvimento Full Stack · Experiências Web · Tecnologia 3D**

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-VISITAR-183D2B?style=for-the-badge)](https://dreyyy0000.github.io/drey-portfolio/)
[![GitHub](https://img.shields.io/badge/GITHUB-VER_PROJETOS-24292F?style=for-the-badge&logo=github)](https://github.com/dreyyy0000)

---

*História das Pimentas*

**A tecnologia como meio de preservar, explorar e compartilhar a cultura brasileira.**

</div>
