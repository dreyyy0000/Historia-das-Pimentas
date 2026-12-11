# História das Pimentas — Pimentas e Molhos Tradicionais do Brasil

Acervo editorial interativo em **3D na Web (WebGL / Three.js)** dedicado à trajetória histórica, botânica e gastronômica das pimentas nativas do gênero *Capsicum* no Brasil e dos molhos tradicionais servidos nas cozinhas e restaurantes do país.

O projeto combina direção de arte inspirada na Mata Atlântica, crônicas históricas reais (século XVI ao XXI), modelos anatômicos 3D em formato `.glb` e shaders GLSL customizados integrados a uma narrativa contínua guiada pela rolagem da página.

---

## Sumário

- [Visão Geral e Conceito](#visão-geral-e-conceito)
- [Arquitetura Visual e Seções do Site](#arquitetura-visual-e-seções-do-site)
- [Recursos Interativos e Controles](#recursos-interativos-e-controles)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Estrutura de Arquivos](#estrutura-de-arquivos)
- [Como Executar Localmente](#como-executar-localmente)
- [Publicação no GitHub Pages](#publicação-no-github-pages)
- [Fontes Históricas e Referências](#fontes-históricas-e-referências)
- [Créditos e Autoria](#créditos-e-autoria)

---

## Visão Geral e Conceito

Mais do que um catálogo visual, **História das Pimentas** é uma jornada documental sobre como frutos domesticados há mais de 6.000 anos por povos indígenas da América do Sul (*ky'ynha*) atravessaram o encontro cultural entre saberes indígenas, africanos e portugueses até se consolidarem nos tabuleiros, fogões a lenha e restaurantes contemporâneos do Brasil.

A paleta alterna superfícies profundas de **verde-esmeralda da Mata Atlântica** (`#0B1410` e `#10251B`), acentos vivos de **Malagueta** (`#EE5B42`) e **Tucupi** (`#E6AF42`), e faixas claras em **papel alabastro** (`#FAF7F0`) e **calcário quente** (`#F1EAE0`) para garantir leitura confortável e ritmo editorial entre os capítulos 3D e os dossiês históricos.

---

## Arquitetura Visual e Seções do Site

O site é organizado em uma sequência contínua de **9 momentos principais** — combinando uma cena WebGL fixa em tela cheia nos 4 primeiros quadros e capítulos editoriais interativos na sequência:

### 1. Abertura 3D Interativa — *Malagueta & Tucupi* (`#sec-0`)
- **Cena WebGL Principal:** Garrafa 3D modelada proceduralmente por revolução (`LatheGeometry`) com vidro refrativo (`MeshPhysicalMaterial` + `RoomEnvironment`), núcleo líquido com atenuação física e emissividade Fresnel, tampa de cera esculpida e rótulo cilíndrico dinâmico.
- **Transição Liquid Wipe (GLSL):** Alterna em tempo real (de forma automática após inatividade ou ao clicar no título gigante / barra inferior) entre **MALAGUETA** (fundo escuro botânico com líquido vermelho-brasa) e **TUCUPI** (fundo ouro açafrão com líquido dourado).
- **Atmosfera 3D:** Campo de partículas luminosas em shader reativo à velocidade da rolagem e luz pontual orbital que acompanha e contorna a garrafa.

### 2. Raízes Nativas — *Nasce no Brasil e Marca* (`#sec-1`)
- Explora a origem sul-americana das pimentas cultivadas milenarmente pelos povos originários.
- Traz ingredientes em paralaxe 3D distribuídos sobre a cena; ao clicar em um ingrediente flutuante, ele gira com resposta física e abre um cartão informativo (*toast* botânico).

### 3. Da Aldeia à Cozinha do Brasil (`#sec-2`)
- Conecta o uso ancestral do moquém amazônico às cozinhas da Bahia, de Minas Gerais e dos restaurantes contemporâneos.
- Apresenta fotografia gastronômica integrada ao plano 3D com atalho direto para o capítulo de molhos tradicionais.

### 4. Cultura do Fogo — *Não é só Picância. É Memória.* (`#sec-3`)
- Síntese em três pilares editoriais: **Origem Indígena**, **Fusão Cultural** e **Nos Restaurantes**, enquanto a garrafa realiza seu movimento gradual de inclinação e saída para dar lugar à galeria botânica 3D.

### 5. Capítulo 01 — *As 5 Pimentas Mais Famosas do Brasil em 3D* (`#sec-5-pimentas`)
- Estúdio 3D dedicado (`GLTFLoader`) exibindo cinco modelos anatômicos em `.glb` com iluminação de três pontos, luz orbital especular, partículas botânicas e sombra sincronizada:
  1. **Malagueta** (*Capsicum frutescens*) — `60.000 – 100.000 SHU`
  2. **Dedo-de-Moça** (*Capsicum baccatum var. pendulum*) — `5.000 – 15.000 SHU`
  3. **Pimenta Biquinho** (*Capsicum chinense*) — `0 – 1.000 SHU`
  4. **Cumari-do-Pará** (*Capsicum chinense*) — `30.000 – 50.000 SHU`
  5. **Pimenta-de-Cheiro** (*Capsicum chinense*) — `10.000 – 25.000 SHU`
- Permite **arrastar para rotacionar em 360°**, **aproximar ou afastar com o scroll do mouse**, centralizar o ângulo e consultar fichas completas com nível de ardência, origem, espécie e presença nos restaurantes brasileiros.

### 6. Capítulo 02 — *Linha do Tempo Histórica* (`#sec-historia`)
- Quatro abas cronológicas interativas com fotografia documental e notas de curiosidade real:
  - **Antes de 1500:** *Ky'ynha & Sabedoria Indígena* (cultivo pré-colombiano e a farinha *jiquitaia* do Alto Rio Negro).
  - **Século XVI · 1500–1587:** *O Mistério do Nome "Malagueta"* (crônicas de Gabriel Soares de Sousa e a transferência de nome nas rotas atlânticas).
  - **Séculos XVII–XIX:** *Dendê, Cachaça & Fogão a Lenha* (fusão afro-indígena-portuguesa e a química natural das conservas).
  - **Restaurantes Hoje:** *Biodiversidade na Mesa Brasileira* (espécies silvestres da Mata Atlântica e do Cerrado e dispersão ecológica por aves).

### 7. Capítulo 03 — *Curiosidades Reais: Botânica & Cultura* (`#sec-curiosidades`)
- Grade interativa em formato acordeão respondendo a perguntas reais com base científica e histórica:
  - Por que a água não apaga o ardor da capsaicina (receptor `TRPV1`), enquanto leite e óleos ajudam.
  - Como a Dedo-de-Moça brasileira deu origem à "pimenta calabresa" das pizzarias.
  - Por que cronistas coloniais chamavam as espécies nativas de *"pimentas da terra"*.
  - Como agricultores de Minas Gerais selecionaram a aromática Pimenta Biquinho quase sem ardor.

### 8. Capítulo 04 — *Os Molhos Tradicionais nos Restaurantes do Brasil* (`#sec-molhos`)
- Dossiê interativo com cinco receitas emblemáticas de norte a sul do país:
  - **Tucupi com Murupi & Cumari** (Pará & Amazonas)
  - **Molho Lambão & Azeite de Pimenta** (Bahia & Recôncavo)
  - **Jiquitaia Ancestral** (Alto Rio Negro · Povos Baniwa e Tukano)
  - **Conserva Mineira na Cachaça ou Óleo** (Minas Gerais & Interior)
  - **Molho à Campanha com Dedo-de-Moça** (Rio de Janeiro, São Paulo & Sul)
- Cada item apresenta matriz cultural, história de preparo, ingredientes tradicionais e pratos em que é servido nos restaurantes.

### 9. Capítulo 05 — *Encerramento Cultural, Caderno Botânico & Rodapé* (`#sec-final`)
- Painel conclusivo com síntese numérica do acervo e acesso direto ao topo ou ao visualizador 3D.
- **Caderno Botânico (`#drawer-panel`):** Gaveta lateral acessível pelo botão **ACERVO** no cabeçalho ou pelos links do rodapé, reunindo três abas: **Glossário** (termos tupi e técnicas como *ky'ynha* e *moquém*), **Fontes Reais** e **Escala Scoville**.
- **Barra Flutuante Inferior (`#floating-dock`):** Controle rápido de sabor (*Malagueta / Tucupi*), giro de 360° da garrafa e navegação numerada por capítulos (`01` a `08`).

---

## Recursos Interativos e Controles

- **Barra de Progresso de Leitura:** Indicador contínuo fixo no topo da tela sincronizado com a rolagem suave via **Lenis**.
- **Coreografia de Entrada & Brilho Especular:** Revelação progressiva das seções via `IntersectionObserver` e halo suave guiado pelo cursor nos cartões interativos.
- **Acessibilidade e Preferência de Movimento:** Suporte completo a `prefers-reduced-motion`, navegação por teclado (`focus-visible`), atributos ARIA e textos alternativos descritivos para leitores de tela.

---

## Tecnologias Utilizadas

- **HTML5 / CSS3 / JavaScript (ES Modules)** em arquitetura leve de página única.
- **[Three.js v0.160.0](https://threejs.org/)** (`RoomEnvironment`, `GLTFLoader`, `MeshPhysicalMaterial`, `ShaderMaterial` customizado em GLSL).
- **[Lenis v1.1.13](https://lenis.darkroom.engineering/)** para rolagem suave sincronizada manualmente ao loop `requestAnimationFrame`.
- **[Vite](https://vitejs.dev/)** para servidor de desenvolvimento local e empacotamento de produção.
- **Tipografia (Google Fonts):** *Anton* (títulos de impacto), *Newsreader* (leitura editorial) e *Archivo Narrow* (metadados e índices tabulares).

---

## Estrutura de Arquivos

No pacote pronto para publicação estática (GitHub Pages):

```text
.
├── index.html                  # Aplicação completa (marcação, estilos, shaders e cenas 3D)
├── README.md                   # Documentação do projeto
├── .nojekyll                   # Garante publicação direta de todos os assets no GitHub Pages
├── models/                     # Modelos 3D anatômicos das 5 pimentas brasileiras
│   ├── 01_malagueta.glb
│   ├── 02_dedo_de_moca.glb
│   ├── 03_pimenta_biquinho.glb
│   ├── 04_cumari_do_para.glb
│   └── 05_pimenta_de_cheiro.glb
└── src/
    └── assets/
        └── images/             # Texturas e fotografias brasileiras usadas nas cenas e capítulos
            ├── brazilian_food_card_1796881378071.jpg
            ├── brazilian_ingredients_sheet_1796881379355.jpg
            ├── scenery_atlantic_coast_1796881378999.jpg
            ├── scenery_brazilian_kitchen_1796881380126.jpg
            ├── scenery_hero_botanical_1796881377884.jpg
            └── scenery_pepper_farm_1796881379016.jpg
```

---

## Como Executar Localmente

> **Observação importante:** Por utilizar módulos ES, shaders e carregamento assíncrono de modelos `.glb`, o navegador bloqueia a abertura direta via `file://`. Utilize um servidor HTTP local simples.

### Opção 1 — Servidor estático rápido (pacote GitHub)
```bash
# Com Python 3
python3 -m http.server 3000

# Ou com Node.js
npx serve . -l 3000
```
Depois, acesse `http://localhost:3000` no navegador.

### Opção 2 — Ambiente completo com Vite (repositório de desenvolvimento)
```bash
npm install
npm run dev
```

---

## Publicação no GitHub Pages

1. Crie um novo repositório no GitHub (por exemplo, `historia-das-pimentas`).
2. Envie todos os arquivos do pacote (`index.html`, `models/`, `src/`, `.nojekyll` e `README.md`) para a branch `main`.
3. No repositório do GitHub, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta **`/ (root)`**.
5. Clique em **Save** e aguarde alguns instantes para o site ficar disponível em `https://<seu-usuario>.github.io/<nome-do-repositorio>/`.

---

## Fontes Históricas e Referências

- **Gabriel Soares de Sousa (1587):** *Tratado Descritivo do Brasil* — registro colonial das *"pimentas da terra"* cultivadas na Bahia.
- **Luís da Câmara Cascudo (1967):** *História da Alimentação no Brasil* — formação indígena, africana e portuguesa da culinária brasileira.
- **Embrapa Hortaliças:** Pesquisas sobre diversidade genética e domesticação de espécies de *Capsicum* no Brasil.

---

## Créditos e Autoria

Idealizado e desenvolvido por **[Drey](https://dreyyy0000.github.io/drey-portfolio/)**.
#   H i s t o r i a - d a s - P i m e n t a s  
 #   H i s t o r i a - d a s - P i m e n t a s  
 