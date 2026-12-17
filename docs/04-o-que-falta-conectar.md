# O que falta conectar para as agentes trabalharem de verdade

Sem enfeite: o que já funciona, o que é só visual e o que depende de uma conexão.

## Só visual
- **O escritório** (artifact): as bonequinhas, o elevador, a fila e os status são simulação. Nenhuma agente real muda de status ali. Para isso seria preciso um lugar onde as agentes gravam o status delas (o Trello, por exemplo) e o escritório lendo esse lugar. Dá para fazer depois.

## Já funciona hoje, dentro do Claude
- **Cada agente como Projeto**: crie um Projeto por agente e cole o prompt de `prompts/` nas instruções. Você manda o material e ela devolve o rascunho com o bloco STATUS no fim.
- **Busca na web**: Lia e Duda já podem pesquisar.
- **Suas skills**: proposta BySocial (Vera), carrossel Instagram (Iris), Método Abelha (Rita).
- **Conectores já ativos na sua conta**: Trello, Metricool, Google Drive e Canva.

## Precisa conectar ou montar

| # | O quê | Quem depende | Situação hoje | O que fazer |
|---|---|---|---|---|
| 1 | **Quadros no Trello** | Todas, sobretudo Gabi, Nina e Helena | Trello conectado, quadros ainda não existem | Criar: Inbox (Gabi), Prospecção com as etapas Leads novos, Abordado, Respondeu, Conversa, Call marcada, Proposta, Fechado, Perdido (Lia, Nina), um quadro por cliente (Clara, Iris, Maya, Lara) e Conteúdo BySocial (Júlia). Posso criar quando você quiser |
| 2 | **WhatsApp** | Gabi | **Não existe conector** | Opção simples: no WhatsApp, abrir a conversa com você mesma, Exportar conversa, mandar o .txt para a Gabi uma vez por dia. Opção automática: WhatsApp Business API (via Twilio, Z-API ou similar) mais Zapier ou Make encaminhando cada mensagem para o Inbox do Trello. Custa uma assinatura [confirmar valores com o fornecedor] |
| 3 | **Áudios do WhatsApp** | Gabi | Áudio exportado não vira texto sozinho | Transcrever antes (o próprio WhatsApp transcreve em alguns aparelhos) ou incluir transcrição na automação |
| 4 | **Instagram** | Sofia, Nina, Bela | O conector existe na sua conta mas **precisa de autorização** | Autorizar o conector do Instagram nas configurações de conectores do claude.ai. Mesmo conectado, nada é enviado sem você aprovar |
| 5 | **Instagram dos clientes** | Sofia | Cada perfil de cliente precisa de acesso próprio | Pedir acesso de cada cliente como conta profissional ligada a uma página do Facebook [confirmar com cada cliente] |
| 6 | **Biblioteca de Anúncios da Meta** | Lia, Duda | A busca na web nem sempre abre a Biblioteca | Usar o Claude in Chrome (extensão) para a Lia navegar na Biblioteca e nos perfis |
| 7 | **Gerenciador de Anúncios da Meta** | Tina | Sem conector | Por enquanto: exportar CSV ou mandar prints. Depois: conferir se o Metricool da sua conta já puxa os anúncios dos clientes |
| 8 | **Metricool dos clientes** | Maya, Rita | Metricool conectado | Confirmar se todos os 5 perfis (Panobianco Marajoara, Nexo, Team MR, Real One, BySocial) estão como marcas no Metricool |
| 9 | **Planilha financeira** | Olívia | Não existe | Criar uma planilha no Google Drive com cliente, valor, vencimento e renovação. Os valores vêm de você |
| 10 | **Horário fixo da Helena (17h30)** | Helena | Um Projeto no Claude não roda sozinho | Criar uma tarefa agendada (no Cowork ou numa sessão do Claude Code) que todo dia às 17h30 lê os quadros do Trello e gera o boletim. Posso criar quando os quadros existirem |
| 11 | **Fichas dos clientes** | Clara, Sofia, Iris, Lara | Campos [confirmar] nos prompts | Completar nicho, público, tom, regras e identidade visual de Team MR e Real One, e detalhes de Panobianco Marajoara e Nexo |
| 12 | **Tabela de preços** | Vera | Não existe nos prompts | Mandar sua tabela de valores. Sem ela, toda proposta sai com [confirmar valor] |

## Ordem que eu sugiro
1. Fichas dos clientes e tabela de preços (só você tem essa informação)
2. Quadros no Trello
3. Criar os 16 Projetos com os prompts
4. Autorizar o Instagram
5. Gabi com exportação manual do WhatsApp por uma semana, e só depois decidir se vale automatizar
6. Tarefa agendada da Helena
