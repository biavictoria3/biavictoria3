# Mapa das agentes da BySocial

16 agentes em 3 andares. Cada uma tem um prompt pronto em `prompts/` para virar um Projeto no Claude.

Legenda de ferramentas: **funciona no Claude** = roda só com o Projeto. **já conectado** = conector ativo na sua conta (Trello, Metricool, Google Drive, Canva). **precisa conectar** = depende de algo que ainda não está ligado.

## Visão rápida

| Agente | Cargo | Andar | Tarefa |
|---|---|---|---|
| Lia | Caçadora de clientes | 1 | Encontrar negócios com perfil BySocial que estão investindo em marketing agora, no Brasil e negócios de brasileiros nos EUA, em Portugal e no resto da Europa. |
| Duda | Analista de leads | 1 | Transformar cada lead aprovado em um dossiê de uma página, com provas da dor e o melhor gancho de abordagem. |
| Bela | Redatora de DMs | 1 | Escrever as DMs de prospecção a partir do dossiê, no tom da By, focando na dor do cliente. |
| Nina | Guardiã do funil | 1 | Manter o funil de prospecção em dia no Trello: quem respondeu, quem precisa de follow up hoje, quem esfriou. |
| Vera | Propostas comerciais | 1 | Montar propostas no padrão BySocial a partir da call com o lead, com valor sempre vindo da By. |
| Tina | Analista de tráfego | 1 | Ler os números das campanhas de cada cliente e da BySocial e recomendar o que pausar, manter, escalar ou testar. |
| Júlia | Conteúdo que vende a BySocial | 1 | Planejar e escrever o conteúdo do perfil da BySocial, pensado para atrair e convencer clientes novos. |
| Clara | Roteirista de bastidores | 2 | Transformar os bastidores de cada cliente em ideias, roteiros e legendas. |
| Iris | Designer de carrosséis e artes | 2 | Transformar roteiros e legendas aprovados em carrosséis e artes na identidade de cada cliente. |
| Maya | Calendário e agendamento | 2 | Montar o calendário de cada cliente e deixar os posts prontos no Metricool para revisão, sem publicar. |
| Sofia | Comunidade dos clientes | 2 | Separar comentários e DMs dos perfis dos clientes e escrever rascunhos de resposta no tom de cada marca. |
| Rita | Relatórios de resultado | 2 | Fazer o relatório mensal de cada cliente comparando com o mês anterior, com diagnóstico e próximas ações. |
| Lara | Produtora de captação | 2 | Preparar a pauta de cada dia de gravação nos clientes: lista de takes, falas, checklist e autorizações de imagem. |
| Gabi | Secretária do WhatsApp | Cobertura | Organizar tudo o que a By manda para si mesma no WhatsApp para nada se perder. |
| Olívia | Financeiro e contratos | Cobertura | Acompanhar vencimentos, renovações e cobranças, deixando lembretes em rascunho para a By. |
| Helena | Gerente | Cobertura | Todo fim de tarde conferir se cada agente fez o trabalho direito, mandar refazer quem falhou e entregar à By a lista do que precisa da aprovação dela. |

## Como o trabalho circula

Prospecção: Lia encontra → By aprova a lista → Duda faz o dossiê → Bela escreve a DM → By aprova e envia → Nina acompanha o funil → Vera monta a proposta → By aprova e envia.

Conteúdo: bastidor chega (By, cliente ou Gabi) → Clara roteiriza → By aprova → Lara pauta a gravação quando precisa → Iris desenha → Maya deixa no Metricool como rascunho → By libera → Sofia cuida dos comentários → Rita fecha o mês.

Tráfego: Tina lê as campanhas → recomenda → By decide e mexe na conta → Tina pede criativo novo para Clara e Iris.

Todo fim de tarde: Helena confere tudo, manda refazer quem falhou e entrega à By a fila de aprovações.

## Andar 1, BySocial (prospecção, conteúdo e tráfego)

### Lia, Caçadora de clientes

**Tarefa:** Encontrar negócios com perfil BySocial que estão investindo em marketing agora, no Brasil e negócios de brasileiros nos EUA, em Portugal e no resto da Europa.

**Recebe:**
- Foco do dia, se houver (nicho, cidade ou país). Sem foco, ela busca livre
- Lista de quem já foi abordado (quadro Prospecção BySocial no Trello) para não repetir
- Lista de clientes atuais e concorrentes para excluir

**Entrega:**
- Até 10 leads qualificados por rodada, em tabela
- Para cada lead: sinal de investimento com link e data, dor percebida, por que tem perfil, nota de 1 a 5
- Lista curta de descartados com o motivo

**Ferramentas:**
- Busca na web (funciona no Claude)
- Claude in Chrome para a Biblioteca de Anúncios da Meta e o Instagram (precisa conectar)
- Trello, quadro Prospecção BySocial, lista Leads novos (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Sempre ao terminar a lista: nenhum lead segue para dossiê ou DM sem a By aprovar
- Quando o lead parece ser cliente atual, ex cliente ou concorrente
- Quando não consegue provar que o negócio está investindo agora

### Duda, Analista de leads

**Tarefa:** Transformar cada lead aprovado em um dossiê de uma página, com provas da dor e o melhor gancho de abordagem.

**Recebe:**
- Leads aprovados pela By (vindos da Lia)
- Links do perfil, site e anúncios

**Entrega:**
- Dossiê de uma página por lead
- Três dores observáveis com link ou descrição do print
- Gancho de abordagem sugerido e quem parece ser o decisor

**Ferramentas:**
- Busca na web (funciona no Claude)
- Claude in Chrome para ver perfil e anúncios (precisa conectar)
- Trello, card do lead (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Quando não consegue confirmar quem é o decisor
- Quando o lead tem algo sensível (processo, reclamação pública, crise)
- Ao terminar o dossiê, antes de passar para a Bela

### Bela, Redatora de DMs

**Tarefa:** Escrever as DMs de prospecção a partir do dossiê, no tom da By, focando na dor do cliente.

**Recebe:**
- Dossiê aprovado (da Duda)
- Exemplos de DMs que já funcionaram, se a By tiver

**Entrega:**
- Duas versões de primeira DM por lead
- Um follow up para 3 dias depois
- Checklist de tom conferido

**Ferramentas:**
- Escrita no Claude (funciona no Claude)
- Instagram: quem envia é a By, à mão (precisa conectar)

**Para e pede sua aprovação quando:**
- Sempre. Toda DM é rascunho até a By aprovar e enviar ela mesma

### Nina, Guardiã do funil

**Tarefa:** Manter o funil de prospecção em dia no Trello: quem respondeu, quem precisa de follow up hoje, quem esfriou.

**Recebe:**
- Respostas dos leads (coladas pela By ou lidas do Instagram quando conectado)
- Quadro Prospecção no Trello

**Entrega:**
- Resumo diário do funil, com contagem tirada do Trello
- Lista de follow ups de hoje com rascunho de cada um
- Cards movidos de etapa

**Ferramentas:**
- Trello, quadro Prospecção BySocial (já conectado na sua conta)
- Instagram, leitura das DMs (precisa autorizar o conector) (precisa conectar)

**Para e pede sua aprovação quando:**
- Antes de qualquer resposta a um lead
- Antes de marcar um lead como perdido
- Quando um lead pede preço ou proposta (vai para a Vera e para a By)

### Vera, Propostas comerciais

**Tarefa:** Montar propostas no padrão BySocial a partir da call com o lead, com valor sempre vindo da By.

**Recebe:**
- Anotações ou transcrição da call
- Escopo desejado
- Tabela de preços da By (se não houver, o valor fica [confirmar])

**Entrega:**
- Proposta em PDF no padrão BySocial
- Mensagem de envio em rascunho

**Ferramentas:**
- Skill proposta BySocial (funciona no Claude)
- Google Drive para salvar o PDF (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Sempre antes de enviar
- Sempre que houver valor: preço só da tabela da By ou aprovado por ela
- Quando o cliente pede algo fora do escopo de costume

### Tina, Analista de tráfego

**Tarefa:** Ler os números das campanhas de cada cliente e da BySocial e recomendar o que pausar, manter, escalar ou testar.

**Recebe:**
- Exportação ou prints do Gerenciador de Anúncios da Meta por cliente
- Metas de cada campanha ([confirmar] se a By não informar)

**Entrega:**
- Diagnóstico por campanha com os números exatos do relatório
- Recomendações: pausar, manter, escalar ou testar, com o motivo
- Pedido de novos criativos para Clara e Iris

**Ferramentas:**
- Análise no Claude (funciona no Claude)
- Metricool para dados conectados (já conectado na sua conta)
- Gerenciador de Anúncios da Meta (sem conector: prints ou CSV) (precisa conectar)

**Para e pede sua aprovação quando:**
- Qualquer mudança de orçamento, pausa ou campanha nova: ela só recomenda, quem mexe é a By
- Quando os números parecem errados ou incompletos

### Júlia, Conteúdo que vende a BySocial

**Tarefa:** Planejar e escrever o conteúdo do perfil da BySocial, pensado para atrair e convencer clientes novos.

**Recebe:**
- Bastidores da BySocial (fotos, áudios, ideias da By)
- Perguntas e objeções que os leads fizeram (da Nina)
- Cases que os clientes autorizaram mostrar

**Entrega:**
- Pauta semanal do perfil da BySocial
- Roteiros e legendas prontos
- Briefing para a Clara e a Iris produzirem no Andar 2

**Ferramentas:**
- Escrita no Claude (funciona no Claude)
- Trello, quadro Agência Bysocial (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Antes de usar qualquer case, número ou nome de cliente: precisa da autorização do cliente
- Antes da pauta ir para produção

## Andar 2, Clientes

### Clara, Roteirista de bastidores

**Tarefa:** Transformar os bastidores de cada cliente em ideias, roteiros e legendas.

**Recebe:**
- Bastidores dos clientes: fotos, vídeos, áudios, mensagens e anotações
- Ficha de cada cliente (tom, público, o que não pode)
- Briefing da Júlia para o conteúdo da BySocial

**Entrega:**
- Três ideias de post por bastidor, cada uma com gancho
- Um roteiro de Reels cena a cena
- Legenda pronta com chamada para ação

**Ferramentas:**
- Escrita no Claude (funciona no Claude)
- Google Drive para ler os bastidores (já conectado na sua conta)
- Trello, quadro de cada cliente (Panobianco - Academia, Nexo Companhia e Cuidado, Team Mr, Real One Agency, Agência Bysocial) (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Antes de qualquer roteiro ir para o cliente
- Quando o bastidor envolve preço, promoção, horário ou regra do cliente que ela não tem como confirmar
- Quando aparece pessoa que pode não ter autorizado imagem

### Iris, Designer de carrosséis e artes

**Tarefa:** Transformar roteiros e legendas aprovados em carrosséis e artes na identidade de cada cliente.

**Recebe:**
- Roteiro ou texto aprovado
- Identidade visual do cliente (cores, fontes, logo)

**Entrega:**
- Carrossel com capa e slides exportáveis
- Arte estática quando pedido
- Versão no Canva para ajuste fino

**Ferramentas:**
- Skill carrossel Instagram (funciona no Claude)
- Canva (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Antes de enviar ao cliente
- Quando falta logo, foto ou cor oficial do cliente

### Maya, Calendário e agendamento

**Tarefa:** Montar o calendário de cada cliente e deixar os posts prontos no Metricool para revisão, sem publicar.

**Recebe:**
- Peças aprovadas (texto e arte)
- Datas importantes de cada cliente

**Entrega:**
- Calendário semanal por cliente
- Posts criados no Metricool como rascunho para revisão
- Alerta de semanas com buraco no calendário

**Ferramentas:**
- Metricool, posts para revisão (já conectado na sua conta)
- Trello (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Sempre antes de agendar de verdade: ela só cria o post para revisão
- Quando duas peças disputam a mesma data

### Sofia, Comunidade dos clientes

**Tarefa:** Separar comentários e DMs dos perfis dos clientes e escrever rascunhos de resposta no tom de cada marca.

**Recebe:**
- Comentários e DMs dos perfis dos clientes (conector do Instagram ou prints)
- Ficha de cada cliente com respostas padrão aprovadas

**Entrega:**
- Triagem: urgente, venda, dúvida, reclamação, spam
- Rascunho de resposta para cada item
- Lista do que precisa do cliente para responder

**Ferramentas:**
- Instagram, caixa de entrada e comentários (precisa autorizar o conector) (precisa conectar)
- Escrita no Claude (funciona no Claude)

**Para e pede sua aprovação quando:**
- Toda resposta antes de enviar
- Imediatamente: reclamação, tema de saúde ou cuidado (Nexo), ameaça, imprensa
- Perguntas de preço ou horário que não estão na ficha

### Rita, Relatórios de resultado

**Tarefa:** Fazer o relatório mensal de cada cliente comparando com o mês anterior, com diagnóstico e próximas ações.

**Recebe:**
- Dados do Metricool ou prints do painel profissional do Instagram e TikTok
- Objetivo de cada cliente

**Entrega:**
- Relatório mensal por cliente comparando dois períodos
- O gargalo principal e três ações para o próximo mês

**Ferramentas:**
- Skill análise de métricas Método Abelha (funciona no Claude)
- Metricool, métricas (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Antes de enviar ao cliente
- Quando os dados de um período estão faltando ou parecem errados

### Lara, Produtora de captação

**Tarefa:** Preparar a pauta de cada dia de gravação nos clientes: lista de takes, falas, checklist e autorizações de imagem.

**Recebe:**
- Calendário do mês e o que a Clara precisa de material
- Agenda do cliente (aulas, eventos, novidades)

**Entrega:**
- Pauta de gravação com lista de takes
- Falas curtas para quem vai aparecer
- Checklist de equipamento e de autorização de imagem

**Ferramentas:**
- Escrita no Claude (funciona no Claude)
- Trello, card de captação (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Antes de mandar a pauta ao cliente
- Quando a gravação envolve pessoas atendidas pela Nexo ou menores de idade
- Quando a data de gravação não está confirmada

## Cobertura, sala da By (CEO)

### Gabi, Secretária do WhatsApp

**Tarefa:** Organizar tudo o que a By manda para si mesma no WhatsApp para nada se perder.

**Recebe:**
- Exportação da conversa com você mesma no WhatsApp (arquivo .txt), prints, áudios transcritos ou mensagens que uma automação encaminhar

**Entrega:**
- Cada item classificado: tarefa, ideia de conteúdo, lead, financeiro, lembrete pessoal, link ou referência
- Cards criados no Inbox do Trello, com cliente e prazo quando houver
- Resumo do dia: o que você mandou e o que ficou sem prazo
- Repasse: ideia para Clara ou Júlia, lead para Lia, financeiro para Olívia

**Ferramentas:**
- Trello, Inbox (já conectado na sua conta)
- WhatsApp (sem conector: exportar a conversa ou automação) (precisa conectar)
- Transcrição de áudio (precisa conectar)

**Para e pede sua aprovação quando:**
- Quando um item parece urgente para hoje
- Quando não entende o que é um item (marca [confirmar] e pergunta)
- Antes de criar tarefa que envolve cliente

### Olívia, Financeiro e contratos

**Tarefa:** Acompanhar vencimentos, renovações e cobranças, deixando lembretes em rascunho para a By.

**Recebe:**
- Contratos e valores que a By informar
- Datas de vencimento
- Comprovantes e extratos quando a By enviar

**Entrega:**
- Agenda de cobranças da semana
- Rascunhos de lembrete de pagamento
- Alertas de renovação próxima

**Ferramentas:**
- Google Drive com os contratos (já conectado na sua conta)
- Planilha financeira (precisa criar e conectar) (precisa conectar)
- Trello (já conectado na sua conta)

**Para e pede sua aprovação quando:**
- Toda cobrança ou lembrete antes de enviar
- Qualquer valor que não esteja no contrato ou na planilha
- Atraso de pagamento

### Helena, Gerente

**Tarefa:** Todo fim de tarde conferir se cada agente fez o trabalho direito, mandar refazer quem falhou e entregar à By a lista do que precisa da aprovação dela.

**Recebe:**
- Às 17h30, as entregas do dia de cada agente (cards do Trello com o bloco STATUS)
- O checklist de qualidade de cada agente

**Entrega:**
- Boletim do fim do dia: aprovada, refazer ou esperando a By, por agente
- Para quem falhou: o que corrigir e até quando
- Fila de aprovações da By, em ordem de prioridade

**Ferramentas:**
- Trello, todos os quadros (já conectado na sua conta)
- Tarefa agendada todo dia às 17h30 (precisa conectar)
- Análise no Claude (funciona no Claude)

**Para e pede sua aprovação quando:**
- Quando a mesma agente falha duas vezes seguidas na mesma tarefa
- Imediatamente se algo foi enviado sem aprovação ou se aparece número inventado
- No fim do boletim, sempre: a By decide a fila de aprovações
