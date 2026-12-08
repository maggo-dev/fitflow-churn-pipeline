# FitFlow Churn Pipeline

Pipeline de análise de dados em Python para investigar o aumento nas taxas de cancelamento (churn) da rede de academias FitFlow.

## Problema de Negócio
Os cancelamentos subiram nos últimos meses. O objetivo deste projeto é transformar uma demanda ampla em perguntas investigáveis, auditar a qualidade da base de alunos e validar se a **Promoção Verão** é a real causa do churn ou se o fator determinante é o engajamento (frequência de check-ins) no primeiro mês.

## Estrutura do Projeto
```text
├── data/
│   ├── raw/          # Dados brutos (ignorados no Git)
│   └── sample/       # Amostra sintética para testes de reprodutibilidade
├── src/              # Código-fonte modularizado
├── tests/            # Testes unitários e de qualidade de dados (pytest)
├── requirements.txt  # Dependências travadas do projeto
└── README.md
```

## Como Configurar e Executar Localmente

1. Clone este repositório e acesse a pasta raiz.
2. Crie e ative o ambiente virtual:
    python -m venv .venv
    # Windows (PowerShell):
    .\.venv\Scripts\Activate.ps1
3. Instale as dependências:
    pip install -r requirements.txt

