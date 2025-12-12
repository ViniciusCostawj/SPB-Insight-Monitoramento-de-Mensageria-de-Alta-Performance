SPB Insight — Monitoramento de Mensageria de Alta Performance
📌 Visão Geral

O SPB Insight é uma aplicação Fullstack criada para rastrear, consolidar e auditar o ciclo de vida das mensagens do Sistema de Pagamentos Brasileiro (SPB) — incluindo PACS, STR e DDA — de forma unificada e em tempo real.

O projeto resolve um problema crítico: a fragmentação de dados, onde logs ficam distribuídos entre 5 tabelas operacionais e 4 tabelas de legado, dificultando o diagnóstico de latência, rastreamento de consumo e identificação do responsável pelo processamento.

🚩 O Desafio

No cenário operacional do SPB, cada mensagem pode trafegar por diferentes fluxos e tabelas:

spi.operacao

csspi.operacao

consolid.operacao

consolid02.operacao

spb.operacao

tabelas de legado correspondentes

Localizar corretamente:

quem consumiu a mensagem,

tempo total de entrega e consumo,

status por origem,

XMLs associados,

…era um processo manual, lento e sujeito a erros, exigindo diversas consultas SQL complexas.

💡 A Solução Desenvolvida

Foi criada uma arquitetura que combina backend otimizado com frontend focado em UX, permitindo que operadores visualizem toda a trajetória de uma mensagem em segundos.

✔ Backend (Python + Flask)

Consolidação automática de múltiplas tabelas usando SQL com UNION ALL.

Análise de histórico e identificação de consumidor real via UOW.

Cálculo inteligente do Time-to-Consume.

Dashboard com métricas agregadas usando agrupamento e cálculos de performance.

✔ Frontend (React + Tailwind)

Painel completo com:

Busca integrada

Agrupamento lógico por NUOP

Expansão dos XMLs em tela

Rastreio visual de legado

Indicadores coloridos de performance

Dashboard com barras animadas

✨ Principais Funcionalidades
🔍 1. Busca Unificada de Mensageria

Algoritmo que consulta simultaneamente múltiplas origens usando:

UNION ALL

filtros refinados (datas, NUOP, codmsg)

limite seguro de performance (até 500 registros)

🔎 2. Rastreamento Inteligente (Legado + UOW)

A lógica identifica quando a mensagem foi:

Apenas disponibilizada (sem consumo)

Realmente consumida (UOW válido)

Por quem, com login, ISPB, descrição e horários

Inclui cálculo automático:

delta = consumo - entrega

Com classificação visual:

Rápido (< 1s)

Médio (1s–5s)

Lento (> 5s)

🧩 3. Agrupamento por NUOP

Consolida múltiplas mensagerias e origens em um único bloco visual por operação.

📊 4. Dashboard Operacional

Mostra:

Total de consumos

Tempo médio geral

Distribuição por performance (Rápido / Médio / Lento)

Com gráficos animados feitos 100% no frontend.

🛠 Tecnologias Utilizadas
Frontend

React.js

Tailwind CSS

Font Awesome / Lucide Icons

Babel Standalone para JSX direto no navegador

Backend

Python

Flask

Flask-CORS

psycopg2 (PostgreSQL Driver)

SQL com:

CTEs

Joins

UNION ALL

filtros otimizados

Banco de Dados

PostgreSQL

Múltiplos schemas (spi, csspi, consolid, spb)

Tabelas operacionais e tabelas de legado

📂 Estrutura do Projeto
/backend
  ├── api.py               # API Flask com 3 rotas principais
  ├── requirements.txt     # Dependências

/frontend
  └── sistema_spb.html     # Interface React standalone com Tailwind

🔧 Endpoints Principais
POST /api/consultar-operacoes

Consolida operações em tempo real.

POST /api/rastrear-legado

Rastreia consumo histórico usando UOW e LegID.

POST /api/dashboard

Gera métricas agregadas do período.

📦 Como executar
Backend
pip install -r requirements.txt
python api.py


Executa em:
http://0.0.0.0:5000

Frontend

Basta abrir o arquivo:

sistema_spb.html


O React é carregado via CDN e se conecta diretamente ao backend.

👤 Autor

Vinicius Costa de Paula
Cientista da Computação · Desenvolvedor Fullstack · Especialista em mensageria SPB
GitHub: https://github.com/ViniciusCostawj
