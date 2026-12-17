# Escritório de agentes da BySocial

- `docs/01-mapa-das-agentes.md`: as 16 agentes, com cargo, andar, tarefa, o que recebem, o que entregam, ferramentas e quando pedem aprovação
- `prompts/`: um prompt por agente, pronto para colar nas instruções de um Projeto no Claude
- `escritorio/index.html`: o escritório visual interativo (um único arquivo)
- `docs/04-o-que-falta-conectar.md`: o que ainda precisa ser conectado

As agentes ficam todas em `build.py`. Para mudar uma, edite lá e rode `python3 build.py`: isso gera de novo o mapa, os prompts e o escritório.
