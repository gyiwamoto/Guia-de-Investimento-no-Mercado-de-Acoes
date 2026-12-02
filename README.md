# Segundo Cérebro: Guia de Investimento no Mercado de Ações

> *"Quero montar no Gemini Notebook um segundo cérebro sobre um guia de investimento em ações, com fontes confiáveis em vídeo e em texto."*

Este repositório documenta a construção de um **Segundo Cérebro** desenvolvido no **Gemini Notebook** (antigo NotebookLM) [1]. O objetivo do projeto é criar um assistente de aprendizado especializado em mercado de ações e finanças pessoais, fundamentado exclusivamente em fontes verificadas em texto e vídeos, garantindo respostas precisas, sem alucinações e com rastreabilidade total [1, 5].

---

## 🔗 Link do Bloco de Notas Compartilhado

- 📌 **Gemini Notebook Público**: `[suspicious link removed]`
> *Confirmação de Privacidade:* O bloco de notas não expõe dados pessoais, senhas ou materiais privados [6, 7].

---

## 📚 Fontes Utilizadas e Critérios de Confiabilidade

O segundo cérebro foi alimentado com 10 fontes selecionadas segundo critérios rigorosos de autoridade, oficialidade e transparência metodológica [2, 8]:

1. **Guia CVM do Investidor - Como Funciona a Bolsa de Valores (Portal Gov.br / CVM)** [9]
   - *Motivo da Confiança:* Publicação oficial da Comissão de Valores Mobiliários (CVM), autarquia que fiscaliza o mercado de capitais no Brasil [9, 10]. Fornece a base jurídica sobre intermediação, livro de ofertas e liquidação [4, 11].
2. **FUNDAMENTALISTA (Ágora Investimentos)** [12]
   - *Motivo da Confiança:* Relatório técnico elaborado por equipe credenciada de análise, detalhando demontrações contábeis, múltiplos de mercado e valuation por fluxo de caixa descontado [12-14].
3. **Como Investir na Bolsa de Valores e Lucrar com Ações (Daniel Souza / Alta Books)** [15]
   - *Motivo da Confiança:* Livro focado na filosofia de *Value Investing* e sócio de longo prazo, desmistificando o mercado e orientando a escolha racional de ativos [16-18].
4. **Financeone - E-book - INVESTIDOR INICIANTE** [19]
   - *Motivo da Confiança:* Guia educativo para o alinhamento de perfil de risco e visão geral de ativos de renda variável [19].
5. **Como verificar a confiabilidade das fontes na pesquisa escolar (GeraProva)** [20]
   - *Motivo da Confiança:* Define o protocolo de checagem crítica (autoria, atualização, evidências e confirmação por fontes independentes) aplicado na curadoria do projeto [2, 8].
6. **Vídeos do YouTube (Aulas B3 Educacional / CVM Oficial)** [5]
   - *Motivo da Confiança:* Mídias institucionais importadas via URL, cujas transcrições foram analisadas e cruzadas com os textos oficiais [5].
7. **Documentações de Portfólio e GitHub (Data Hire Club, Neps Academy, iuricode, Zenodo, DIO)** [1, 21-24]
   - *Motivo da Confiança:* Guias de boas práticas e letramento digital para estruturação do repositório, documentação do projeto e uso ético de IA [1, 23, 25, 26].

---

## 🎯 Diretrizes de Comportamento do Notebook (Prompting)

Para assegurar a fidelidade às fontes, a IA do bloco de notas opera sob o espaço do chat central e do Estúdio com as seguintes diretrizes [27, 28]:

- **Grounding Estrito**: A IA responde apenas utilizando o conteúdo das fontes ativas no painel lateral [27, 28].
- **Citação Obrigatória**: Cada frase contendo fato ou dado deve exibir marcadores de citação `[i]` vinculados aos trechos originais [28].
- **Declaração de Lacunas**: Quando uma dúvida não estiver coberta pelos arquivos, o assistente declara abertamente a ausência da informação em vez de inventar dados [28].

---

## ❓ Evidências de Validação: Perguntas, Respostas e Citações

Abaixo estão exemplos do chat demonstrando a resposta fundamentada do assistente:

### Pergunta 1: Qual é o objetivo principal da Análise Fundamentalista e como ela estabelece o valor de uma empresa?
> **Resposta do Notebook:**
> A análise fundamentalista tem o objetivo de avaliar alternativas de investimento a partir do processamento de informações das empresas, conjuntura macroeconômica e panorama setorial [3]. O seu objetivo central é estabelecer o valor justo para uma empresa, respaldando decisões de investimento sob a premissa básica de que esse valor é definido pela capacidade futura da empresa de gerar lucros [3].

### Pergunta 2: Como funciona o processo de liquidação das operações com ações no Brasil?
> **Resposta do Notebook:**
> A liquidação física e financeira das operações com ações na B3 é realizada pela Clearing [4]. Esse procedimento ocorre no prazo de dois dias úteis após a negociação, conhecido como D+2 [4]. Ao final desse prazo, as ações ficam disponíveis na conta de custódia do comprador e o dinheiro fica na conta do vendedor [4].

### Pergunta 3: Quais critérios devem ser analisados para verificar se uma fonte de pesquisa na internet é confiável?
> **Resposta do Notebook:**
> A verificação de confiabilidade exige analisar a autoria (experiência do autor ou instituição), a data de publicação ou atualização, a presença de evidências/referências e a confirmação dos dados por outras fontes independentes [2, 8]. Apenas um layout bonito ou o uso do domínio `.gov` servem como pistas de procedência, mas não garantem a veracidade sem a checagem do conteúdo [2, 29].

---

## 📦 Estrutura do Repositório e Artefatos Baixados

Os arquivos gerados no painel Estúdio do Gemini Notebook e as evidências do chat foram salvos no repositório [30, 31]:

```text
segundo-cerebro-investimentos/
├── README.md                          # Este documento de apresentação
├── midia/
│   ├── mapa_mental_investimentos.png  # Mapa mental exportado do Estúdio
│   └── slides_guia_investimento.pdf   # Apresentação em PDF gerada no Estúdio
└── prints/
    ├── evidencia_citacao_01.png       # Print do chat demonstrando as citações [i]
    └── evidencia_citacao_02.png       # Print do painel de fontes ativas
