# PNAD COVID-19 – Hospital Analytics Pipeline

Pipeline analítico construído para apoiar o planejamento hospitalar em cenários de surtos epidemiológicos, utilizando os microdados públicos da **PNAD COVID-19 (IBGE)**.

O projeto organiza dados populacionais, clínicos e socioeconômicos em uma arquitetura **Bronze → Silver → Gold**, gerando indicadores estratégicos para tomada de decisão hospitalar.

---

## Objetivo

Responder perguntas como:

- Como evoluíram os sintomas respiratórios ao longo do tempo?
- Quais regiões tiveram maior gravidade clínica?
- Quem mais buscou atendimento?
- A taxa de internação aumentou ou diminuiu?
- Como prever pressão hospitalar futura?

O foco é **transformar dados populacionais em sinais operacionais hospitalares**.

---

## Fonte de Dados

**Instituto Brasileiro de Geografia e Estatística (IBGE)**  
Pesquisa: PNAD COVID-19  
Portal oficial: https://covid19.ibge.gov.br/pnad-covid/

### Meses analisados
- Maio/2020
- Agosto/2020
- Novembro/2020

Microdados públicos, anonimizados, em CSV.

---

## Arquitetura (Medalhão)

```
Bronze  → dados brutos
Silver  → dados tratados/padronizados
Gold    → métricas e painéis analíticos
```

Fluxo:

```
CSV (IBGE)
   ↓
Ingestão Python (main.py)
   ↓
Postgres (tabelas Silver)
   ↓
Views SQL (Gold)
   ↓
Dashboards / análises
```

---

## Estrutura do Projeto

```
pnad-covid-hospital-analytics/
│
├── data/
│   ├── raw/
│   ├── 
│
├── src/
│   └── main.py
│
├── sql/
│   ├── views.sql
│   └── analytics.sql
│
├── docs/
│   ├── relatorio.pdf
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

##  Tecnologias

- Python
- Pandas
- PostgreSQL
- SQL
- Matplotlib / Seaborn
- Arquitetura Bronze/Silver/Gold

---

## 🚀 Como Executar

### 1. Clonar
```
git clone https://github.com/seuusuario/hospital-pnad-analytics.git
cd hospital-pnad-analytics 
```

### 2. Criar ambiente
```
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

### 3. Instalar dependências
```
pip install -r requirements.txt
```

### 4. Baixar dados
Baixe manualmente os CSVs no portal do IBGE e coloque em:

```
data/raw/
```

### 5. Rodar pipeline
```
python src/main.py
psql -f sql/views.sql
psql -f sql/analytics.sql
```

---

## Principais Métricas Geradas

- % com algum sintoma
- % falta de ar (gravidade)
- taxa de internação entre quem buscou atendimento
- indicadores por UF
- indicadores por faixa etária
- desigualdade por escolaridade/plano de saúde

---

## Insights Operacionais

- Sintomas caíram ao longo do tempo, mas a gravidade entre atendidos aumentou
- "Falta de ar" é melhor indicador sentinela de pressão hospitalar
- Heterogeneidade regional exige planejamento local
- Modelos de previsão devem incluir capacidade hospitalar além de sintomas

---

## Observações

- Dados públicos e anonimizados
- Arquivos brutos não versionados (tamanho elevado)
- Projeto acadêmico para fins educacionais

---

## Criado por

Bianca Lima das Neves  
Pós Tech – Data Analytics | FIAP
