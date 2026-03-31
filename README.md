# Análise de Vendas de Cursos IA

Projeto de análise exploratória e business intelligence aplicado a dados de vendas de cursos de inteligência artificial, com foco em retenção de clientes, receita e perfil de consumidor.

---

## Estrutura do Projeto

```
big_data_atv/
├── analise_vendas.ipynb          # Notebook principal com toda a análise
├── vendas_cursos_ia.csv          # Dataset com 1.200 registros de clientes
└── analise_vendas_cursos_ia.pptx # Apresentação dos resultados
```

---

## Dataset

**Arquivo:** `vendas_cursos_ia.csv`  
**Registros:** 1.200 clientes

| Coluna | Tipo | Descrição |
|---|---|---|
| `id_cliente` | Inteiro | Identificador único do cliente |
| `idade` | Float | Idade do cliente (18–120) |
| `sexo` | Texto | Gênero: `F`, `M`, `Nao_Informado`, `Outro` |
| `data_adesao` | Data | Data de início da assinatura |
| `plano` | Texto | Plano contratado: `Gratuito`, `Basico`, `Premium` |
| `status` | Texto | Status atual: `Ativo` ou `Cancelado` |
| `valor_mensal` | Float | Valor mensal pago (R$ 0, 49,90 ou 99,90) |
| `suporte_tickets` | Inteiro | Número de chamados de suporte abertos |
| `feedback_score` | Float | Nota de satisfação (1–10) |
| `meses_ativo` | Inteiro | Tempo de assinatura em meses |
| `total_gasto` | Float | Valor total gasto pelo cliente |

---

## Etapas da Análise

### 1. Carregamento e Inspeção dos Dados
- Leitura do CSV com `pandas`
- Visualização das primeiras linhas e tipos de dados
- Estatísticas descritivas gerais

### 2. Qualidade dos Dados
- Identificação de valores nulos (`idade`: 45, `feedback_score`: 30, `total_gasto`: 20)
- Conversão de valor textual `"quarenta_e_nove"` para numérico
- Remoção de idades inválidas (< 0 ou > 120)
- Correção de erros de precisão em ponto flutuante

### 3. Análise de Churn por Plano
- Taxa de cancelamento (%) por tipo de plano
- Taxa de retenção e identificação do plano com maior fidelização
- Tempo médio até o cancelamento por plano

### 4. Suporte e Satisfação
- Correlação entre número de tickets e cancelamento
- Churn por faixa de tickets abertos (0–2, 3–5, 6–8, 9+)
- Correlação entre tickets e nota de feedback
- Análise de custo de suporte por R$ de receita por plano

### 5. Análise de Feedback
- Taxa de cancelamento por faixa de satisfação (1–3, 4–5, 6–7, 8–10)
- Nota média por plano e por faixa etária
- Detecção de churners com alta satisfação (potencial ameaça competitiva)

### 6. Receita e LTV (Lifetime Value)
- Receita recorrente mensal estimada por plano
- LTV médio segmentado por Plano + Faixa Etária + Gênero
- Top 10 segmentos de maior valor e top 5 de menor valor

### 7. Padrões Temporais
- Crescimento anual de novos clientes
- Sazonalidade na aquisição por mês
- Plano mais popular por período de adesão
- Taxa de cancelamento por ano de adesão

### 8. Perfil do Cliente de Alto Valor
- Identificação do top 10% por `total_gasto` (percentil 90)
- Distribuição por plano, gênero e faixa etária
- Métricas médias: feedback, tickets, tempo ativo, gasto total

### 9. Score de Risco de Churn
- Modelo de pontuação (0–3) com três fatores de risco:
  - Feedback baixo (< 5)
  - Muitos tickets (> 5)
  - Cliente recente (< 6 meses)
- Validação do score contra churn real por nível de risco

---

## Tecnologias Utilizadas

| Biblioteca | Uso |
|---|---|
| `pandas` | Manipulação, limpeza, agregação e análise dos dados |

---

## Como Executar

1. Clone ou baixe o repositório
2. Certifique-se de ter o Python instalado com `pandas`:
   ```bash
   pip install pandas
   ```
3. Abra o notebook no Jupyter:
   ```bash
   jupyter notebook analise_vendas.ipynb
   ```
4. Execute as células em ordem sequencial

---

## Principais Insights

- **Retenção:** Planos pagos apresentam taxas de retenção distintas; o modelo de score de risco permite priorizar ações preventivas
- **Suporte:** Alta correlação entre volume de tickets e cancelamento — clientes com 9+ tickets têm churn significativamente maior
- **Satisfação:** Existem clientes que cancelam mesmo com feedback alto (≥ 7), indicando possível perda para concorrência
- **Receita:** Segmentos Premium em faixas etárias de 36–55 anos concentram o maior LTV médio
- **Sazonalidade:** Há meses com pico de adesão, úteis para campanhas de retenção proativa

---

## Contexto Acadêmico

Atividade prática da disciplina de **Big Data**, com foco em análise exploratória de dados (EDA), limpeza de dados e extração de insights de negócio a partir de dados reais de uma plataforma de cursos de IA.
