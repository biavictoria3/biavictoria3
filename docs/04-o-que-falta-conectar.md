# O que funciona, o que precisa de conexão e o que continua manual

Sem enfeite. Atualizado com o sistema de tabela e o modo real do escritório.

## Já funciona só no Claude

| O quê | Como |
|---|---|
| As 16 agentes | Um Projeto no Claude para cada uma, com o prompt de `prompts/` nas instruções. Cada prompt tem entrada, saída, rotina, tom de voz, quem aprova, o momento exato de parar e as regras |
| Linha da tabela | Toda resposta de agente termina com `LINHA DA TABELA` no formato `Agente \| Tarefa \| Cliente \| Status \| Entrega \| Prazo \| O que espera da By` |
| Escritório em modo real | Cole a tabela (Google Sheets, CSV ou as linhas das agentes) em **Atualizar com a tabela real**. Quem está `esperando a By` sobe até a sua porta; quem está `esperando a gerente` vai até a mesa da Helena. Ao aprovar, a linha vira `aprovado`, a agente desce e a tabela atualizada fica pronta para copiar de volta |
| Helena como primeira aprovadora | Ela aprova, manda refazer ou manda a própria agente até você. Ela nunca vai até você |
| Busca na web | Lia e Duda |
| Suas skills | Proposta BySocial (Vera), carrossel Instagram (Iris), Método Abelha (Rita) |
| Conectores já ativos | Trello (quadros Prospecção BySocial, dos clientes, Agência Bysocial e Inbox), Metricool, Google Drive, Canva |

## Precisa de conexão externa

| O quê | Quem depende | Situação | O que fazer |
|---|---|---|---|
| WhatsApp | Gabi | **Não existe conector** | Hoje: exportar a conversa com você mesma e mandar para a Gabi. Automático: WhatsApp Business API (Twilio, Z-API ou similar) com Zapier ou Make mandando cada mensagem para o Inbox do Trello. Custo [confirmar com o fornecedor] |
| Instagram | Sofia, Nina | O conector existe, **falta autorizar** | Autorizar nas configurações de conectores do claude.ai. Mesmo conectado, nada sai sem a sua aprovação |
| Instagram dos clientes | Sofia | Cada perfil precisa de acesso | Conta profissional ligada a uma página do Facebook de cada cliente [confirmar com cada um] |
| Biblioteca de Anúncios da Meta | Lia, Duda | A busca na web nem sempre abre | Claude in Chrome |
| Gerenciador de Anúncios da Meta | Tina | Sem conector | CSV ou prints. Conferir se o Metricool já puxa os anúncios |
| Horários da rotina | Todas, sobretudo Gabi (08:00) e Helena (rodadas e 17:30) | Projeto não roda sozinho | Tarefas agendadas (Cowork ou Claude Code) que leem o Trello e devolvem as linhas da tabela |
| Escritório lendo a planilha sozinho | Você | Hoje é colando | Ligar a página ao Google Sheets ou ao Trello para ler a tabela sem colar. Dá para fazer numa próxima etapa |
| Planilha financeira | Olívia | Não existe | Criar no Google Drive com cliente, valor, vencimento e renovação |

## Continua manual

| O quê | Quem faz | Quando |
|---|---|---|
| Exportar a conversa do WhatsApp | Você | 08:00 |
| Colar respostas de leads e comentários (até autorizar o Instagram) | Você | 09:00 |
| Exportar as campanhas para a Tina | Você | 09:00 |
| Acionar cada agente no horário da rotina | Você, até existirem as tarefas agendadas | Ver `03-rotina-diaria.md` |
| Copiar as linhas da tabela das agentes para a planilha e para o escritório | Você | Quando elas entregarem |
| Atender quem está na sua porta | Você | 17:45 |
| Enviar DMs, mensagens, respostas e propostas | **Sempre você** | 18:00 |
| Completar as fichas de Team MR e Real One e mandar a tabela de preços | Você | Uma vez |

## Ordem sugerida

1. Fichas dos clientes e tabela de preços (só você tem)
2. Criar os 16 Projetos com os prompts
3. Subir `02-tabela-de-tarefas.csv` no Google Sheets: é a sua central
4. Autorizar o Instagram
5. Uma semana com a rotina manual, colando a tabela no escritório no fim do dia
6. Depois disso, tarefas agendadas para Gabi e Helena e o escritório lendo a planilha sozinho
