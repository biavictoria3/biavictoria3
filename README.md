# Sistema de agentes da BySocial

- `docs/01-mapa-das-agentes.md`: as 16 agentes, quem aprova o quê e como o trabalho circula
- `docs/02-tabela-de-tarefas.csv` e `.md`: a tabela que alimenta o escritório (abra o CSV no Google Sheets)
- `docs/03-rotina-diaria.md`: horários de cada agente e o seu dia
- `prompts/`: instruções completas de cada agente, para criar um Projeto no Claude
- `escritorio/index.html`: o escritório animado, com modo real a partir da tabela colada
- `docs/04-o-que-falta-conectar.md`: o que funciona, o que precisa de conexão e o que é manual

As agentes ficam em `build.py` e `operacao.py`. Depois de mudar, rode `python3 build.py`.
