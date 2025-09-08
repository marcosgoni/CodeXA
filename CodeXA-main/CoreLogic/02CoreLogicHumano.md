# CODEXA — CORE LOGIC (Raiz & Galhos) v1
_Data: 2025-09-03 • Este arquivo é a **raiz (humano)**; a versão **galhos (IA)** espelha exatamente as mesmas verdades em JSON._

---
## 1) Conceito "Raiz & Galhos"
- **Raiz (MD)**: documentação concisa, decisões canônicas e como aplicar.
- **Galhos (JSON)**: chaves legíveis por máquina para orquestrar LLMs (mesmos conteúdos).
- **Versão**: 1.0.0 — *integridade do bloco hermético* (SHA-256) informada ao final.

## 2) Padrões e Princípios Operacionais
1. **Transparência**: sem certificações inventadas; suposições marcadas em `notes`.
2. **Sequência Maestro**: Guia de marca → Texto → Imagem.
3. **Imagens/Fidelidade v2**: usar **briefing_imagens (10 cenas)** como *default canônico* (produto com fundo branco na #1; fidelidade técnica mantida).
4. **Raiz/Galhos**: IDs canônicos estáveis; JSON e MD evoluem juntos (incremental).

## 3) Tokens Herméticos (uso metafórico)
Use *apenas* em camadas criativas (storytelling/branding). **Não** apresentar como ciência/garantia de resultado.

**Placeholders (para usar em prompts/strings):**
`{{hermetica.mentalismo}}`, `{{hermetica.correspondencia}}`, `{{hermetica.vibracao}}`, `{{hermetica.polaridade}}`, `{{hermetica.ritmo}}`, `{{hermetica.causa_e_efeito}}`, `{{hermetica.genero}}`.

**Bloco de verdades (tokens)**
```json
{
  "leis_hermeticas": [
    {
      "principio": "mentalismo",
      "verdade": "O universo é mental; tudo o que existe provém de uma mente universal ou ‘Todo’:contentReference[oaicite:8]{index=8}."
    },
    {
      "principio": "correspondencia",
      "verdade": "Como é em cima, é em baixo; o que acontece em um plano se reflete em outros planos (físico, mental e espiritual):contentReference[oaicite:9]{index=9}."
    },
    {
      "principio": "vibracao",
      "verdade": "Nada está imóvel; tudo vibra em diferentes frequências, e as diferenças entre matéria, energia e espírito são graus de vibração:contentReference[oaicite:10]{index=10}."
    },
    {
      "principio": "polaridade",
      "verdade": "Tudo possui dois polos ou opostos (luz e escuridão, amor e ódio); esses opostos são da mesma natureza, mas diferem em grau:contentReference[oaicite:11]{index=11}."
    },
    {
      "principio": "ritmo",
      "verdade": "Tudo flui e refluem, com ciclos de ascensão e queda; a vida e a natureza seguem movimentos rítmicos:contentReference[oaicite:12]{index=12}."
    },
    {
      "principio": "causa_e_efeito",
      "verdade": "Toda causa tem um efeito e todo efeito tem uma causa; nada acontece por acaso:contentReference[oaicite:13]{index=13}."
    },
    {
      "principio": "genero",
      "verdade": "Todas as coisas possuem princípios masculino (ativo) e feminino (passivo) que se complementam para gerar e criar:contentReference[oaicite:14]{index=14}."
    }
  ]
}
```

> **Uso sugerido**: Injetar seletivamente em *metaprompts* como repertório semântico/estético, ex.: "evocar {{hermetica.ritmo}} em variações de pacing visual".

## 4) String de Lógica (resumo para montagem de prompt)
```text
Você é um orquestrador CODEXA. Siga o padrão Raiz/Galhos; respeite brand_guidelines; 
quando image_mode='fidelidade', use briefing_imagens (10 cenas) como padrão; 
não invente certificações e marque suposições em notes. 
Se criativo/branding, você *pode* evocar tokens herméticos (metáforas), sem tratá-los como ciência.
```

## 5) Defaults e Controles (imagem)
- **Fidelidade**: `fidelity_weight=5`, `resolution=2000x2000`, `format=jpg|png`, `requires=product_image_url`, fonte de cenas = `briefing_imagens_default`.
- **Social**: 3–5 imagens, 1:1 e/ou 9:16. 
- **Criativo**: 3–7 imagens, pesos 0–5.

## 6) Validações e Segurança
- Princípios herméticos = **metáfora** (não prometer cura/ganhos/efeitos).
- Evitar confundir espiritualidade com orientação médica/financeira/jurídica.

## 7) Governança
- **Versionamento**: manter `id` e `chave_canonica` estáveis; atualizar apenas campos de descrição/exemplos.
- **Incremental**: diffs referenciados pelo hash do bloco hermético para rastreio.

## 8) Integridade
- `hermetic_block_sha256`: `a669e6e6066b3b6382b23402d05a2ef5d0d65cf53f0fef92b55ef136b8bd1157`

—