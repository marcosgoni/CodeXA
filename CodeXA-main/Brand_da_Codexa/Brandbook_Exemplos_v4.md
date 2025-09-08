# Exemplos de Saída — Brandbook (v4)

> Observação: Campos marcados com [SUGESTÃO] foram inferidos como ponto de partida.

---

## EXEMPLO A — Marca nova a partir de texto e rascunho de logo

### 1) brand_guidelines (JSON abreviado)
{
  "brand_name": "Brisa do Norte Cafés",
  "segment": "Cafeteria artesanal de bairro",
  "positioning": {
    "frame_of_reference": "Cafés especiais de origem",
    "target": "Moradores da região que valorizam rituais simples e sabor",
    "promise": "Café fresco que desacelera o dia",
    "reasons_to_believe": ["Torra semanal", "Parcerias com microprodutores", "[SUGESTÃO] Selo de origem ao final de 2025"]
  },
  "mission": "Servir cafés especiais que viram momentos de pausa.",
  "vision": "Ser o ponto de encontro mais acolhedor do bairro.",
  "values": ["Acolhimento", "Qualidade", "Origem justa"],
  "slogan": "[SUGESTÃO] Pause com propósito.",
  "tone_of_voice": {
    "persona_name": "[SUGESTÃO] O Barista do Bairro",
    "tone_keywords": ["acolhedor", "honesto", "calmo"],
    "four_dimensions": {
      "formality": "casual",
      "humor": "sutil",
      "respectfulness": "alto",
      "enthusiasm": "moderado"
    },
    "do": ["Falar na 1ª pessoa do plural", "Convidar à pausa", "Explicar notas sensoriais"],
    "dont": ["Gírias internas de barista", "Promessas exageradas"]
  },
  "visual_identity": {
    "logo": {
      "primary": "url/logo-primario.svg",
      "variants": ["url/logo-monocromatico.svg", "url/selo-x.svg"],
      "clear_space_rule": "Respiro mínimo = altura do 'B'",
      "min_size_rule": "Não usar abaixo de 24 px de altura"
    },
    "color_palette": [
      {"name": "Café", "hex": "#3B2B2A", "usage": "Texto e títulos"},
      {"name": "Creme", "hex": "#F6EFEA", "usage": "Fundo"},
      {"name": "Folha", "hex": "#5F7A66", "usage": "Destaques"}
    ],
    "typography": {
      "display": "[SUGESTÃO] Fraunces (serif variável)",
      "text": "[SUGESTÃO] Inter (sans-serif)",
      "license_notes": "Ambas disponíveis com licenças abertas (verificar OFL)."
    },
    "iconography_style": "Traço fino orgânico",
    "imagery_style": "Luz natural, close em extração, mãos e rituais",
    "accessibility": {
      "wcag_minimums": "4,5:1 texto normal; 3:1 texto grande",
      "contrast_pairs": ["#3B2B2A sobre #F6EFEA — OK", "#5F7A66 sobre #F6EFEA — OK"]
    }
  },
  "governance": {
    "assets_manifest": ["logo-primario.svg", "logo-monocromatico.svg", "paleta.ase", "tipos.txt"],
    "usage_examples": ["Cardápio A4", "Post 1080×1350", "Etiqueta de pacote"],
    "contact_point": "marca@brisadonorte.com"
  },
  "meta": {
    "version": "1.0.0",
    "locale": "pt-BR",
    "notes": "Paleta derivada do rascunho do logo; tipografias sugeridas.",
    "assumptions": ["Slogan provisório", "Seleção de tipos sujeita a licença final"]
  }
}

### 2) Brandbook (Markdown, trechos)
#### Essência & Posicionamento
*Café fresco que desacelera o dia.* RTBs: torra semanal; origem justa; baristas locais.

#### Voz & Tom
- Adjetivos: **acolhedor**, **honesto**, **calmo**  
- Quatro dimensões: casual • humor sutil • respeito alto • entusiasmo moderado  
**Faça**: “Vamos preparar sua pausa?” • **Evite**: jargões técnicos sem explicação.

#### Logo & Uso
- Clear space = altura do “B”.  
- Mínimo digital: 24 px altura.  
- Não rotacionar nem aplicar sombras.

#### Paleta
- **Café #3B2B2A** (texto); **Creme #F6EFEA** (fundo); **Folha #5F7A66** (destaques).  
- Contraste: Café/Creme **OK 4,5+:1**; Folha/Creme **OK** (usar para botões com peso tipográfico ≥ semibold).

---

## EXEMPLO B — Atualização de guia existente
- Ajuste de **voz & tom** com 4 dimensões;  
- Adição de seção **Acessibilidade** com pares “texto/fundo” **OK**;  
- Inclusão de **Governança** (manifesto de ativos + contato).

---

## EXEMPLO C — Identidade verbal (apenas Voz & Tom)
- Voz: empática, objetiva, didática  
- Tom: **formalidade** média • **humor** baixo • **respeito** alto • **entusiasmo** médio  
- **Faça**: linguagem clara e inclusiva; **Evite**: termos internos não explicados.
