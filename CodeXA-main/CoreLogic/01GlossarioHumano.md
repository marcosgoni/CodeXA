# CODEXA — GLOSSÁRIO UNIFICADO (v2)


https://github.com/user-attachments/assets/f44bee4a-23e8-4af7-a1c9-087bdd5c9b2c


_Data: 2025-09-03 • Idioma padrão: **pt-BR** • Este arquivo é a **fonte de verdade para humanos** (a versão IA JSON acompanha este conteúdo)._

---

## 1) Convenções e Critérios
- **Raiz/Galhos**: campos canônicos (id, chave_canonica, categoria, idiomas) + explicações, exemplos e relações.
- **Sem duplicatas**; aliases apontam para o canônico.
- **Rastreabilidade**: cada verbete aponta fontes/evidências quando aplicável.
- **Padrão pt-BR** (+ en-US opcional).
- **Compatível com Maestro**: rationale curto, etapas numeradas e checklist no relatório.

## 2) Entradas & Saídas
- **Entradas**: `CORE-logic/**/*.json`, `e-com quest/**/*.json`, `agents config/**/*.json` (semântica consolidada).
- **Saídas**: este **Markdown** + `CODEXA_UNIFICADO_IA.json` (idêntico em verdade).
- **Importante (Imagens/Fidelidade)**: a **sequência fixa** foi **substituída** por **`briefing_imagens` neuroemocional (10 cenas)** como **default canônico**.

## 3) Taxonomia de Categorias
- **A**: Texto • **B**: WebDev • **C**: Pesquisa • **D**: Copilot • **E**: Multi‑tarefas • **F1/F2/F3**: Imagens (visão/geração/edição).

## 4) Esquema do Verbete (Raiz/Galhos)
Campos obrigatórios: `termo`, `id` (kebab), `categoria`, `idiomas.pt-BR`, `fonte`.

## 5) Regras de Normalização
- `id` em kebab-case; `chave_canonica` em snake_case.
- Consolidar variações; manter canônico estável (merge: *canonic-first*).

## 6) Pipeline (operacional)
1. Descoberta → 2. Extração → 3. Agrupamento → 4. Classificação (A–F/F1–F3) →
5. Redação raiz/galhos → 6. Rastreio de fonte → 7. Dedup → 8. Gerar MD/JSON →
9. Atualizar índice → 10. Relatório.

## 7) Fallbacks
- Definição insuficiente → marcar `DEFINIÇÃO_PENDENTE` + tarefa.
- Categoria ambígua → escolher a mais próxima e explicar em `observacoes`.
- Fonte ausente temporariamente → `pendente_fonte=true`.

## 8) Política de Atualização
- **Incremental** por hash de conteúdo (`index.hash_conteudo`).
- **Controle de mudanças**: notas de diff nos `observacoes` quando redefinir algo.
- **Compatibilidade**: manter `id` e `chave_canonica` estáveis.

## Sumário por Categoria
- [A. TEXTO](#a---a.-texto)
- [B. WebDev](#b---b.-webdev)
- [C. Pesquisa](#c---c.-pesquisa)
- [D. Copilot](#d---d.-copilot)
- [E. Multi‑tarefas Empresa](#e---e.-multi‑tarefas-empresa)
- [F1. Imagem → Texto](#f1---f1.-imagem--texto)
- [F2. Texto → Imagem/Vídeo](#f2---f2.-texto--imagem-vídeo)

---

## A. TEXTO
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Bullet points
id: bullet-points
categoria: A
aliases: [bullets, pontos]
chave_canonica: bullets
idiomas:
  pt-BR: "Tópicos curtos que evidenciam benefícios e características."
  en-US: "Short bullets highlighting benefits and features."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Bullets"
    evidencia: "Até 10; priorizar mais atraentes"
ultima_atualizacao: "2025-09-03"
tags: [beneficios]

### termo: Categoria do Produto
id: categoria-do-produto
categoria: A
aliases: [category, categoria]
chave_canonica: category
idiomas:
  pt-BR: "Segmento ou tipo do produto, usado para contextualizar linguagem e foco."
  en-US: "Product segment or type used to contextualize wording and focus."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Categoria do produto"
    evidencia: "Especificidade recomendada"
ultima_atualizacao: "2025-09-03"
tags: [taxonomia]

### termo: Descrição (Narrativa)
id: descricao-narrativa
categoria: A
aliases: [description, narrativa]
chave_canonica: description
idiomas:
  pt-BR: "Texto corrido com storytelling (problema→solução→provas→CTA)."
  en-US: "Storytelling copy (problem→solution→proofs→CTA)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Descrição"
    evidencia: "Estrutura StoryBrand; objetividade"
ultima_atualizacao: "2025-09-03"
tags: [storybrand]

### termo: Descrição do Produto
id: descricao-do-produto
categoria: A
aliases: [product_description, descricao]
chave_canonica: product_description
idiomas:
  pt-BR: "Texto descritivo com características, funcionalidades e benefícios principais."
  en-US: "Descriptive text with features, functions and key benefits."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Descrição do produto"
    evidencia: "Base para narrativa"
ultima_atualizacao: "2025-09-03"
tags: [texto, narrativa]

### termo: Dicas de Uso
id: dicas-de-uso
categoria: A
aliases: [tips, recommendations]
chave_canonica: tips
idiomas:
  pt-BR: "Sugestões de uso/manutenção pós-venda."
  en-US: "Post-sale usage/maintenance suggestions."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Dicas"
    evidencia: "3–5 dicas curtas; opcional"
ultima_atualizacao: "2025-09-03"
tags: [pos-venda]

### termo: Diferenciais do Produto
id: diferenciais-do-produto
categoria: A
aliases: [differentials, unique_selling_points]
chave_canonica: differentials
idiomas:
  pt-BR: "Vantagens competitivas únicas a destacar como benefícios."
  en-US: "Unique competitive advantages to highlight as benefits."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Diferenciais"
    evidencia: "Transformados em bullets"
ultima_atualizacao: "2025-09-03"
tags: [beneficios]

### termo: Emoção Desejada
id: emocao-desejada
categoria: A
aliases: [desired_emotion]
chave_canonica: desired_emotion
idiomas:
  pt-BR: "Emoção principal a ser evocada pelo material."
  en-US: "Primary emotion the material should evoke."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Emoção desejada"
    evidencia: "1–2 emoções, guia sutil"
ultima_atualizacao: "2025-09-03"
tags: [psicologia]

### termo: FAQ
id: faq
categoria: A
aliases: [perguntas_frequentes]
chave_canonica: faq
idiomas:
  pt-BR: "Perguntas frequentes com respostas objetivas."
  en-US: "Frequently asked questions with concise answers."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/FAQ"
    evidencia: "≥ 3 perguntas e respostas"
ultima_atualizacao: "2025-09-03"
tags: [objeções]

### termo: Idioma de Saída
id: idioma-de-saida
categoria: A
aliases: [language, locale]
chave_canonica: language
idiomas:
  pt-BR: "Locale da saída textual (padrão pt-BR)."
  en-US: "Output locale for text (default pt-BR)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Idioma de saída"
    evidencia: "Afeta unidades e referências culturais"
ultima_atualizacao: "2025-09-03"
tags: [localizacao]

### termo: Itens Inclusos
id: itens-inclusos
categoria: A
aliases: [items_included, acompanha]
chave_canonica: items_included
idiomas:
  pt-BR: "Lista do conteúdo da caixa/acessórios."
  en-US: "List of box contents/accessories."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Itens inclusos"
    evidencia: "Importante para dúvidas do cliente"
ultima_atualizacao: "2025-09-03"
tags: [ficha-tecnica]

### termo: Marketplace
id: marketplace
categoria: A
aliases: []
chave_canonica: marketplace
idiomas:
  pt-BR: "Plataforma de e-commerce alvo; define regras e limites."
  en-US: "Target e-commerce platform; defines rules and limits."
exemplos_flex:
  - contexto: "Mercado Livre"
    entrada: "marketplace='Mercado Livre'"
    saida_esperada: "Títulos ≤ 60 chars, .TXT estruturado se solicitado"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Marketplace"
    evidencia: "Diretrizes por plataforma"
ultima_atualizacao: "2025-09-03"
tags: [canal]

### termo: Mensagem de CTA
id: mensagem-de-cta
categoria: A
aliases: [cta, cta_message]
chave_canonica: cta_message
idiomas:
  pt-BR: "Chamada para ação direta (botões/fecho da cópia)."
  en-US: "Direct call-to-action (buttons/copy close)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/CTA"
    evidencia: "Curta e imperativa"
ultima_atualizacao: "2025-09-03"
tags: [conversao]

### termo: Nome do Produto
id: nome-do-produto
categoria: A
aliases: [product_name, nome_produto]
chave_canonica: product_name
idiomas:
  pt-BR: "Identificador principal do item utilizado em títulos e narrativas de anúncio."
  en-US: "Primary product identifier used in ad titles and narratives."
exemplos_flex:
  - contexto: "Anúncio em marketplace"
    entrada: "product_name='Smartphone XYZ Pro'"
    saida_esperada: "Títulos e descrição usam o nome objetivamente"
observacoes: |
  - Campo obrigatório para gerar conteúdo otimizado.
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Nome do produto"
    evidencia: "Obrigatório para gerar anúncio"
ultima_atualizacao: "2025-09-03"
tags: [texto, seo]

### termo: Notas (Internas)
id: notas-internas
categoria: A
aliases: [notes, observacoes]
chave_canonica: notes
idiomas:
  pt-BR: "Observações internas: suposições, limites e próximos passos."
  en-US: "Internal notes: assumptions, limits, next steps."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Notes"
    evidencia: "Registra fallbacks e perguntas pendentes"
ultima_atualizacao: "2025-09-03"
tags: [operacional]

### termo: Palavras‑chave
id: palavras-chave
categoria: A
aliases: [keywords, seo_keywords]
chave_canonica: keywords
idiomas:
  pt-BR: "Lista de termos de busca relevantes para SEO do anúncio."
  en-US: "List of search terms relevant for ad SEO."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Palavras‑chave"
    evidencia: "8–12 termos; mistura head+long tail"
ultima_atualizacao: "2025-09-03"
tags: [seo]

### termo: Preenchimento Automático
id: preenchimento-automatico
categoria: A
aliases: [fallback_fields, autofill]
chave_canonica: fallback_fields
idiomas:
  pt-BR: "Modo que permite inferir campos ausentes com notas de suposição."
  en-US: "Mode that infers missing fields with explicit assumption notes."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Preenchimento automático"
    evidencia: "Registra suposições em notes"
ultima_atualizacao: "2025-09-03"
tags: [fallback]

### termo: Prompts de Imagem
id: prompts-de-imagem
categoria: A
aliases: [image_prompts, prompts_visuais]
chave_canonica: image_prompts
idiomas:
  pt-BR: "Sugestões textuais de cenas visuais alinhadas ao anúncio."
  en-US: "Textual suggestions for visual scenes aligned with the ad."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Prompts de imagem"
    evidencia: "Cenário, emoção e foco"
ultima_atualizacao: "2025-09-03"
tags: [imagem, briefing]

### termo: Público-alvo
id: publico-alvo
categoria: A
aliases: [audience, target]
chave_canonica: audience
idiomas:
  pt-BR: "Perfil demográfico/persona para quem o texto é direcionado."
  en-US: "Target demographic/persona the text addresses."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Público-alvo"
    evidencia: "Personalização do tom"
ultima_atualizacao: "2025-09-03"
tags: [persona]

### termo: Scripts de Vendas
id: scripts-de-vendas
categoria: A
aliases: [scripts, sales_scripts]
chave_canonica: scripts
idiomas:
  pt-BR: "Textos curtos para abordagem, pós-venda e recuperação."
  en-US: "Short scripts for outreach, post-sale and cart recovery."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Scripts"
    evidencia: "Formato estruturado em JSON"
ultima_atualizacao: "2025-09-03"
tags: [engajamento]

### termo: Tagline
id: tagline
categoria: A
aliases: [chamada_promocional]
chave_canonica: tagline
idiomas:
  pt-BR: "Frase curta de campanha/produto usada como mote."
  en-US: "Short campaign/product line used as a motif."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Tagline"
    evidencia: "Diferente do slogan de marca"
ultima_atualizacao: "2025-09-03"
tags: [campanha]

### termo: Tipo de Conteúdo
id: tipo-de-conteudo
categoria: A
aliases: [content_type]
chave_canonica: content_type
idiomas:
  pt-BR: "Formato textual a gerar (lista SEO, anúncio completo, descrição livre)."
  en-US: "Textual format to generate (SEO list, full ad, free-form)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Tipo de conteúdo"
    evidencia: "Controla seções da saída"
ultima_atualizacao: "2025-09-03"
tags: [escopo]

### termo: Tom de Voz
id: tom-de-voz
categoria: A
aliases: [tone, voz]
chave_canonica: tone
idiomas:
  pt-BR: "Estilo/redação (formal, técnico, emotivo etc.)."
  en-US: "Stylistic voice (formal, technical, emotive, etc.)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Tom de voz"
    evidencia: "Padrão neutro/profissional se ausente"
ultima_atualizacao: "2025-09-03"
tags: [estilo]

### termo: Títulos
id: titulos
categoria: A
aliases: [titles, headline_options]
chave_canonica: titles
idiomas:
  pt-BR: "Conjunto de 3–5 títulos otimizados (≤ 60 caracteres)."
  en-US: "Set of 3–5 optimized titles (≤ 60 characters)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "TEXTO/Títulos"
    evidencia: "Combina keyword, nome e diferencial"
ultima_atualizacao: "2025-09-03"
tags: [seo, abtest]

## B. WebDev
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Estrutura SEO
id: estrutura-seo
categoria: B
aliases: []
chave_canonica: estrutura_seo
idiomas:
  pt-BR: "Organização on-page (headings, metas, schema, distribuição de keywords)."
  en-US: "On-page organization (headings, metas, schema, keyword distribution)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "WebDev/Estrutura de SEO"
    evidencia: "Boas práticas; legibilidade"
ultima_atualizacao: "2025-09-03"
tags: [seo, web]

### termo: Ficha CB4068
id: ficha-cb4068
categoria: B
aliases: [CB4068]
chave_canonica: ficha_cb4068
idiomas:
  pt-BR: "Template .TXT de anúncio completo, com blocos padronizados."
  en-US: ".TXT template for full ad with standardized blocks."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "WebDev/Ficha CB4068"
    evidencia: "Usar quando output_format=.TXT"
ultima_atualizacao: "2025-09-03"
tags: [template, marketplace]

### termo: Landing Page
id: landing-page
categoria: B
aliases: []
chave_canonica: landing_page
idiomas:
  pt-BR: "Página de destino com foco em conversão, complementar ao marketplace."
  en-US: "Conversion-focused destination page complementing marketplace."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "WebDev/Landing page"
    evidencia: "Coerência com anúncio e CTA claro"
ultima_atualizacao: "2025-09-03"
tags: [web, conversao]

## C. Pesquisa
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Análise de Produto e Mercado
id: analise-de-produto-mercado
categoria: C
aliases: []
chave_canonica: analise_produto_mercado
idiomas:
  pt-BR: "Avaliação de características e voz do cliente para priorização de benefícios."
  en-US: "Assessment of features and customer voice to prioritize benefits."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Pesquisa/Análise de produto"
    evidencia: "Alinha técnica e necessidades reais"
ultima_atualizacao: "2025-09-03"
tags: [pesquisa]

### termo: Benchmark de Concorrentes
id: benchmark-de-concorrentes
categoria: C
aliases: []
chave_canonica: benchmark_concorrentes
idiomas:
  pt-BR: "Análise indireta de anúncios/reviews rivais para insights."
  en-US: "Indirect analysis of rival ads/reviews for insights."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Pesquisa/Benchmark"
    evidencia: "Evita cópia direta"
ultima_atualizacao: "2025-09-03"
tags: [competitivo]

### termo: Busca Web
id: busca-web
categoria: C
aliases: [enable_web_search]
chave_canonica: enable_web_search
idiomas:
  pt-BR: "Sinalizador para consultas externas e enriquecimento de dados."
  en-US: "Flag for external queries and data enrichment."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Pesquisa/enable_web_search"
    evidencia: "Aumenta atualidade"
ultima_atualizacao: "2025-09-03"
tags: [web, seo]

### termo: Janela de Tendência SEO
id: janela-de-tendencia-seo
categoria: C
aliases: [seo_recency_months]
chave_canonica: seo_recency_months
idiomas:
  pt-BR: "Intervalo (meses) para priorizar tendências recentes."
  en-US: "Time window (months) to prioritize recent trends."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Pesquisa/seo_recency_months"
    evidencia: "Com web search ativa"
ultima_atualizacao: "2025-09-03"
tags: [seo, recency]

### termo: Localidade Padrão
id: localidade-padrao
categoria: C
aliases: [default_locale]
chave_canonica: default_locale
idiomas:
  pt-BR: "Locale alvo para pesquisas de keywords e tendências SEO."
  en-US: "Target locale for keyword and trend research."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Pesquisa/default_locale"
    evidencia: "Padrão pt-BR"
ultima_atualizacao: "2025-09-03"
tags: [seo]

## D. Copilot
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Assistente de Código
id: assistente-de-codigo
categoria: D
aliases: []
chave_canonica: assistente_codigo
idiomas:
  pt-BR: "Copiloto para programação e integração com repositórios."
  en-US: "Coding copilot with repository integration."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - Conceito previsto; não aparece explicitamente nos JSON atuais.
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [devops, pendente_fonte]

### termo: Custom GPT
id: custom-gpt
categoria: D
aliases: []
chave_canonica: custom_gpt
idiomas:
  pt-BR: "Instância GPT configurada para necessidades particulares (prompts/parâmetros)."
  en-US: "Configured GPT instance for specific needs (prompts/params)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Copilot/Custom GPT"
    evidencia: "Manutenção via versionamento de prompts"
ultima_atualizacao: "2025-09-03"
tags: [produto]

### termo: Fine-tuning
id: fine-tuning
categoria: D
aliases: []
chave_canonica: fine_tuning
idiomas:
  pt-BR: "Ajuste fino do modelo com dados específicos para especialização."
  en-US: "Model fine-tuning with specific data for specialization."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Copilot/Fine-tuning"
    evidencia: "Opcional; custo e dados necessários"
ultima_atualizacao: "2025-09-03"
tags: [modelo]

### termo: Modo Inicial de Varredura
id: modo-inicial
categoria: D
aliases: [full-scan, incremental]
chave_canonica: modo_inicial
idiomas:
  pt-BR: "Estratégia de ingestão: full-scan (primeira versão) ou incremental (atualizações)."
  en-US: "Ingestion strategy: full-scan (first pass) or incremental (updates)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [ingestao, pendente_fonte]

### termo: Política de Merge
id: politica-de-merge
categoria: D
aliases: [canonic-first, prefer-new]
chave_canonica: politica_merge
idiomas:
  pt-BR: "Estratégia para resolver conflitos de verbetes: canonic-first ou prefer-new."
  en-US: "Strategy to resolve term conflicts: canonic-first or prefer-new."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [governanca, pendente_fonte]

### termo: Prompt Mestre
id: prompt-mestre
categoria: D
aliases: [metaprompt, master_prompt]
chave_canonica: prompt_mestre
idiomas:
  pt-BR: "Instruções-base que definem identidade, estilo e objetivos do agente."
  en-US: "Base instructions defining agent identity, style and objectives."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Copilot/Prompt Mestre"
    evidencia: "Guia comportamento do agente"
ultima_atualizacao: "2025-09-03"
tags: [orquestracao]

### termo: Índice do Glossário
id: indice-do-glossario
categoria: D
aliases: [glossary_index.json]
chave_canonica: glossary_index
idiomas:
  pt-BR: "Arquivo JSON auxiliar com ids, aliases, fontes e hash para controle incremental."
  en-US: "Auxiliary JSON index with ids, aliases, sources and hash for incremental control."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [governanca, pendente_fonte]

## E. Multi‑tarefas Empresa
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Assistente Maestro (Publicidade)
id: assistente-maestro-publicidade
categoria: E
aliases: [maestro, orquestrador]
chave_canonica: assistente_maestro
idiomas:
  pt-BR: "Agente orquestrador que integra Marca, Texto e Imagem para entregar anúncio completo."
  en-US: "Orchestrator agent integrating Brand, Text and Image to deliver a full ad."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/Assistente Maestro"
    evidencia: "Coordena fluxo ponta a ponta"
ultima_atualizacao: "2025-09-03"
tags: [orquestracao]

### termo: Exemplos de Uso
id: exemplos-de-uso
categoria: E
aliases: [usage_examples]
chave_canonica: usage_examples
idiomas:
  pt-BR: "Cenários ilustrativos de aplicação da marca/produto (1–3)."
  en-US: "Illustrative scenarios for brand/product application (1–3)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/usage_examples"
    evidencia: "Hipotéticos, não cases"
ultima_atualizacao: "2025-09-03"
tags: [contexto]

### termo: Guia de Marca
id: guia-de-marca
categoria: E
aliases: [brand_guidelines]
chave_canonica: brand_guidelines
idiomas:
  pt-BR: "Fonte de verdade da identidade (missão, visão, valores, persona, tom e identidade visual)."
  en-US: "Brand identity source of truth (mission, vision, values, persona, tone, visual identity)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/brand_guidelines"
    evidencia: "Validações internas (valores 3–5 etc.)"
ultima_atualizacao: "2025-09-03"
tags: [marca]

### termo: Identidade Visual
id: identidade-visual
categoria: E
aliases: [logo_url, color_palette, fonts]
chave_canonica: identidade_visual
idiomas:
  pt-BR: "Conjunto logo_url, color_palette e fonts usados em materiais."
  en-US: "Set of logo_url, color_palette and fonts used across materials."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/Identidade Visual"
    evidencia: "2–4 cores; 1+ fonte; coerência"
ultima_atualizacao: "2025-09-03"
tags: [marca, visual]

### termo: Informações Adicionais
id: informacoes-adicionais
categoria: E
aliases: [additional_info]
chave_canonica: additional_info
idiomas:
  pt-BR: "Dados extras não cobertos pelos campos padrão."
  en-US: "Extra data not covered by standard fields."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/additional_info"
    evidencia: "Interpretado pelo prompt mestre"
ultima_atualizacao: "2025-09-03"
tags: [contexto]

### termo: Missão
id: missao
categoria: E
aliases: [mission]
chave_canonica: mission
idiomas:
  pt-BR: "Propósito fundamental da marca (até 2 frases)."
  en-US: "Brand's fundamental purpose (max 2 sentences)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/mission"
    evidencia: "Condensada pelo assistente"
ultima_atualizacao: "2025-09-03"
tags: [marca]

### termo: Nome da Marca
id: nome-da-marca
categoria: E
aliases: [brand_name]
chave_canonica: brand_name
idiomas:
  pt-BR: "Identificador oficial da marca; pré-requisito para o guia."
  en-US: "Brand official name; prerequisite for the guide."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/brand_name"
    evidencia: "Obrigatório salvo guia existente"
ultima_atualizacao: "2025-09-03"
tags: [marca]

### termo: Notas do Usuário
id: notas-do-usuario
categoria: E
aliases: [user_notes]
chave_canonica: user_notes
idiomas:
  pt-BR: "Observações específicas e preferências do cliente (internas)."
  en-US: "Customer-specific notes and preferences (internal)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/user_notes"
    evidencia: "Prevalece sobre inferências padrão"
ultima_atualizacao: "2025-09-03"
tags: [contexto]

### termo: Palavras de Tom
id: palavras-de-tom
categoria: E
aliases: [tone_keywords]
chave_canonica: tone_keywords
idiomas:
  pt-BR: "Lista de 3–5 adjetivos que definem o tom de voz."
  en-US: "List of 3–5 adjectives defining tone of voice."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/tone_keywords"
    evidencia: "Remove sinônimos redundantes"
ultima_atualizacao: "2025-09-03"
tags: [marca, voz]

### termo: Persona da Marca
id: persona-da-marca
categoria: E
aliases: [persona_name, persona_description]
chave_canonica: persona
idiomas:
  pt-BR: "Caracterização da voz da marca (nome + descrição)."
  en-US: "Characterization of brand voice (name + description)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/Persona"
    evidencia: "Ambiguidade: marca vs cliente"
ultima_atualizacao: "2025-09-03"
tags: [marca, persona]

### termo: Segmento da Marca
id: segmento-da-marca
categoria: E
aliases: [brand_segment]
chave_canonica: brand_segment
idiomas:
  pt-BR: "Setor de atuação que contextualiza missão/visão e tom."
  en-US: "Operating sector contextualizing mission/vision and tone."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/brand_segment"
    evidencia: "Obrigatório em novo guia"
ultima_atualizacao: "2025-09-03"
tags: [marca]

### termo: Slogan
id: slogan
categoria: E
aliases: [brand_slogan]
chave_canonica: slogan
idiomas:
  pt-BR: "Tagline institucional da marca (opcional; diferente de tagline de produto)."
  en-US: "Institutional brand line (optional; distinct from product tagline)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/Slogan"
    evidencia: "Não confundir com tagline"
ultima_atualizacao: "2025-09-03"
tags: [marca]

### termo: Tipo de Tarefa
id: tipo-de-tarefa
categoria: E
aliases: [task_type]
chave_canonica: task_type
idiomas:
  pt-BR: "Campo que direciona o fluxo (brand, anuncio, texto, imagem)."
  en-US: "Field routing flow (brand, ad, text, image)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/task_type"
    evidencia: "Condicionalmente obrigatório"
ultima_atualizacao: "2025-09-03"
tags: [roteamento]

### termo: Valores
id: valores
categoria: E
aliases: [values]
chave_canonica: values
idiomas:
  pt-BR: "Princípios centrais (3–5 itens) que guiam a marca."
  en-US: "Core principles (3–5 items) guiding the brand."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/values"
    evidencia: "Validação de quantidade"
ultima_atualizacao: "2025-09-03"
tags: [marca]

### termo: Visão
id: visao
categoria: E
aliases: [vision]
chave_canonica: vision
idiomas:
  pt-BR: "Estado futuro aspiracional (máx. 2 frases)."
  en-US: "Aspirational future state (max 2 sentences)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Multi-tarefas/vision"
    evidencia: "Alinhada à missão e segmento"
ultima_atualizacao: "2025-09-03"
tags: [marca]

## F1. Imagem → Texto
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Leitura Factual de Imagem
id: leitura-factual-de-imagem
categoria: F1
aliases: []
chave_canonica: vision_read_factual
idiomas:
  pt-BR: "Capacidade de descrever conteúdo visível mantendo fidelidade objetiva."
  en-US: "Ability to factually describe visible content in images."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [imagem, f1, pendente_fonte]

## F2. Texto → Imagem/Vídeo
_Como usar_: aplicar verbetes da categoria conforme necessidade; manter consistência de tom e validações.

### termo: Briefing de Imagens – Fidelidade (Neuroemocional)
id: briefing-de-imagens-fidelidade-neuroemocional
categoria: F2
aliases: [briefing_imagens, neurobrief_fidelidade, roteiro_visual_fidelidade]
chave_canonica: briefing_imagens_fidelidade_neuro
idiomas:
  pt-BR: "Plano de 10 cenas com tipo, emoção e descrição objetiva para catálogo fiel."
  en-US: "Ten-scene plan with type, emotion and concise description for faithful catalog imagery."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - Aceita `emocao` como string ou lista; o Maestro normaliza. Cena #1 segue regras de capa (fundo branco, sem texto).
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/Modo Fidelidade"
    evidencia: "Sequência padronizada v1 substituída por briefing (expansão)"
ultima_atualizacao: "2025-09-03"
tags: [briefing, emocao]

### termo: Briefing Default (10 cenas)
id: briefing-default-10
categoria: F2
aliases: [briefing_default]
chave_canonica: briefing_imagens_default
idiomas:
  pt-BR: "Conjunto padrão preenchido quando o usuário não fornece briefing completo (completa/corta em 10)."
  en-US: "Default scene set applied when user does not supply a full brief (fills/trims to 10)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [fallback, briefing, pendente_fonte]

### termo: Cores da Campanha
id: cores-da-campanha
categoria: F2
aliases: [colors]
chave_canonica: colors
idiomas:
  pt-BR: "Paleta adicional a aplicar nas composições quando não houver guia."
  en-US: "Additional palette to apply when no brand guide is present."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/colors"
    evidencia: "Evitar conflito com palette oficial"
ultima_atualizacao: "2025-09-03"
tags: [cor]

### termo: Estilo Visual
id: estilo-visual
categoria: F2
aliases: [style]
chave_canonica: style
idiomas:
  pt-BR: "Indicação de estilo (fotografia realista, 3D, minimalista etc.)."
  en-US: "Style hint (photoreal, 3D, minimal, etc.)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/style"
    evidencia: "Prioriza brand_guidelines quando existir"
ultima_atualizacao: "2025-09-03"
tags: [estetica]

### termo: Fallback para Briefing Default
id: fallback-briefing-default
categoria: F2
aliases: []
chave_canonica: fallback_to_default_briefing
idiomas:
  pt-BR: "Completa/usa briefing padrão quando o fornecido está ausente ou incompleto."
  en-US: "Fills/uses default brief when provided one is missing or incomplete."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [fallback, pendente_fonte]

### termo: Formato de Imagem
id: formato-de-imagem
categoria: F2
aliases: [format]
chave_canonica: format
idiomas:
  pt-BR: "Tipo de arquivo de saída (jpg/png)."
  en-US: "Output file type (jpg/png)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/format"
    evidencia: "Padrão jpg; png para transparência"
ultima_atualizacao: "2025-09-03"
tags: [arquivo]

### termo: Forçar Ordem do Briefing
id: forcar-ordem-briefing
categoria: F2
aliases: []
chave_canonica: enforce_brief_order
idiomas:
  pt-BR: "Garante execução na ordem 1→10 do briefing de cenas."
  en-US: "Enforces execution in scenes order 1→10 from the brief."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [controle, pendente_fonte]

### termo: Imagens – Modo Criativo
id: imagens-modo-criativo
categoria: F2
aliases: [criativo]
chave_canonica: modo_criativo
idiomas:
  pt-BR: "Exploração temática com prefixo (tema) e sufixos ponderados."
  en-US: "Thematic exploration with prefix (theme) and weighted suffixes."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/Modo Criativo"
    evidencia: "weights 0–5; 3–7 imagens"
ultima_atualizacao: "2025-09-03"
tags: [brainstorm]

### termo: Imagens – Modo Fidelidade (v2)
id: imagens-modo-fidelidade-v2
categoria: F2
aliases: [fidelidade, fidelity_mode_v2]
chave_canonica: modo_fidelidade_v2
idiomas:
  pt-BR: "Geração fiel ao produto agora guiada por `briefing_imagens` neuroemocional (10 cenas)."
  en-US: "Product-faithful generation guided by a 10-scene neuro-emotional `briefing_imagens`."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - Mantém requisitos técnicos: product_image_url obrigatório, fidelity_weight alto e resolução 2000x2000.
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/Modo Fidelidade"
    evidencia: "~10 imagens; product_image_url; fidelity_weight; resolução padrão"
ultima_atualizacao: "2025-09-03"
tags: [marketplace, catalogo]

### termo: Imagens – Modo Social
id: imagens-modo-social
categoria: F2
aliases: [social]
chave_canonica: modo_social
idiomas:
  pt-BR: "Variações criativas para redes (3–5 imagens; 1:1 e/ou 9:16; pode integrar CTA)."
  en-US: "Creative variations for socials (3–5 images; 1:1 and/or 9:16; may overlay CTA)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/Modo Social"
    evidencia: "3–5 imagens; integra identidade da marca"
ultima_atualizacao: "2025-09-03"
tags: [social, lifestyle]

### termo: Lista de Pesos (Criativo)
id: lista-de-pesos-criativo
categoria: F2
aliases: [weights, pesos]
chave_canonica: weights
idiomas:
  pt-BR: "Importância relativa (0–5) dos elementos criativos (sufixos)."
  en-US: "Relative importance (0–5) of creative elements (suffixes)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/weights"
    evidencia: "Correspondência com número de elementos"
ultima_atualizacao: "2025-09-03"
tags: [ponderacao]

### termo: Número de Imagens
id: numero-de-imagens
categoria: F2
aliases: [number_of_images]
chave_canonica: number_of_images
idiomas:
  pt-BR: "Quantidade de imagens geradas conforme modo/briefing."
  en-US: "Number of images generated as per mode/briefing."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - Fidelidade v2 deriva do briefing (10); Social 3–5; Criativo 3–7.
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/number_of_images"
    evidencia: "Limites por modo"
ultima_atualizacao: "2025-09-03"
tags: [quantidade]

### termo: Peso de Fidelidade
id: peso-de-fidelidade
categoria: F2
aliases: [fidelity_weight]
chave_canonica: fidelity_weight
idiomas:
  pt-BR: "Escala 0–5 que regula aderência à imagem de referência."
  en-US: "0–5 scale controlling adherence to the reference image."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/fidelity_weight"
    evidencia: "Padrão 5; manter produto principal"
ultima_atualizacao: "2025-09-03"
tags: [parametro]

### termo: Políticas por Plataforma
id: politicas-por-plataforma
categoria: F2
aliases: []
chave_canonica: policy_overrides
idiomas:
  pt-BR: "Regras específicas por marketplace (ex.: restringir 'antes/depois' na #2)."
  en-US: "Marketplace-specific rules (e.g., restrict before/after on #2)."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [policy, pendente_fonte]

### termo: Referência do Briefing Default
id: referencia-briefing-default
categoria: F2
aliases: []
chave_canonica: default_briefing_ref
idiomas:
  pt-BR: "Chave que aponta para o conjunto de 10 cenas default."
  en-US: "Key pointing to the default 10-scene set."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: ""
    caminho_json: ""
    evidencia: ""
ultima_atualizacao: "2025-09-03"
tags: [referencia, pendente_fonte]

### termo: Resolução
id: resolucao
categoria: F2
aliases: [resolution, size]
chave_canonica: resolution
idiomas:
  pt-BR: "Dimensões LxA das imagens; afeta qualidade e proporção."
  en-US: "Image width×height; affects quality and aspect ratio."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/resolution"
    evidencia: "Fidelidade 2000x2000; Social 1080x1080/1920"
ultima_atualizacao: "2025-09-03"
tags: [qualidade]

### termo: Tema (Criativo)
id: tema-criativo
categoria: F2
aliases: [theme, prefixo_criativo]
chave_canonica: theme
idiomas:
  pt-BR: "Ideia central para compor imagens no modo criativo."
  en-US: "Central idea to compose images in creative mode."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/theme"
    evidencia: "Usado com sufixos ponderados"
ultima_atualizacao: "2025-09-03"
tags: [conceito]

### termo: URL da Imagem do Produto
id: url-imagem-produto
categoria: F2
aliases: [product_image_url]
chave_canonica: product_image_url
idiomas:
  pt-BR: "Link/arquivo de referência visual obrigatória no modo fidelidade."
  en-US: "Link/file visual reference required in fidelity mode."
exemplos_flex:
  - contexto: "Uso geral no pipeline"
    entrada: "<placeholder>"
    saida_esperada: "<placeholder>"
observacoes: |
  - -
relacoes:
  - tipo: ""
    alvo: ""
fonte:
  - arquivo: "Glossário Expandido CODEXA.pdf"
    caminho_json: "Imagens/product_image_url"
    evidencia: "Obrigatório no modo fidelidade"
ultima_atualizacao: "2025-09-03"
tags: [referencia]


---

## Anexo — Briefing Neuroemocional (Default, 10 cenas)
Este conjunto é **canônico** para o Modo Fidelidade v2 quando o usuário não fornece briefing.
```json
{
  "briefing_imagens_default": [
    {
      "numero": 1,
      "tipo": "Produto com fundo branco",
      "emocao": "Segurança",
      "descricao": "Foto frontal isolada; luz uniforme; sem textos."
    },
    {
      "numero": 2,
      "tipo": "Antes e Depois",
      "emocao": "Ira + Recompensa",
      "descricao": "Comparativo problema vs. solução com produto em uso."
    },
    {
      "numero": 3,
      "tipo": "Produto em uso externo",
      "emocao": "Amor + Liberdade",
      "descricao": "Cenário lifestyle autêntico; interação positiva."
    },
    {
      "numero": 4,
      "tipo": "Close em ajustes/detalhes",
      "emocao": "Segurança",
      "descricao": "Macro de materiais/mecanismos (acabamento)."
    },
    {
      "numero": 5,
      "tipo": "Kit completo",
      "emocao": "Gula",
      "descricao": "Todos os itens inclusos de forma clara e aspiracional."
    },
    {
      "numero": 6,
      "tipo": "Benefícios em infográfico",
      "emocao": "Preguiça + Vaidade",
      "descricao": "3–5 bullets concisos com ícones discretos."
    },
    {
      "numero": 7,
      "tipo": "Textura do material",
      "emocao": "Luxúria",
      "descricao": "Close de textura/costura com luz suave."
    },
    {
      "numero": 8,
      "tipo": "Apelo emocional",
      "emocao": "Pertencimento",
      "descricao": "Interação afetiva real (pessoa + produto)."
    },
    {
      "numero": 9,
      "tipo": "Chamada para ação",
      "emocao": "Curiosidade + Urgência",
      "descricao": "Mensagem direta com selo de satisfação/garantia."
    },
    {
      "numero": 10,
      "tipo": "Prova social/garantia",
      "emocao": "Confiança",
      "descricao": "Selo/nota média + ícones de benefícios‑chave."
    }
  ]
}
```

## Patch de Configuração (ilustrativo)
```json
{
  "image_mode_defaults": {
    "fidelidade": {
      "use_neuro_briefing": true,
      "enforce_brief_order": true,
      "fallback_to_default_briefing": true,
      "default_briefing_ref": "briefing_imagens_default",
      "derive_number_of_images_from_briefing": true,
      "min_images": 10,
      "max_images": 10,
      "requires": [
        "product_image_url"
      ],
      "controls": {
        "fidelity_weight": {
          "default": 5,
          "min": 0,
          "max": 5
        },
        "resolution": {
          "default": "2000x2000"
        },
        "format": {
          "default": "jpg",
          "enum": [
            "jpg",
            "png"
          ]
        }
      }
    }
  }
}
```

---

## Relatório do Agente (v2)
- **Resumo**: substituído pacote fixo do Modo Fidelidade por **briefing neuroemocional (10 cenas)**; verbetes atualizados/criados; índice/hashes previstos no JSON.
- **Verbetes**: 72 (A:23, B:3, C:5, D:7, E:15, F1:1, F2:18).
- **Pendências**: `policy_overrides` por marketplace; padronizar `emocao` (string vs array).
- **Checklist**: ids canônicos; fontes/evidências quando existentes; taxonomia completa; default de imagens versionado neste arquivo.
