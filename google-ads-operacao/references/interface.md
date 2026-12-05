# Interface — google-ads-operacao

**Quando entra:** Operar Google Ads de Pesquisa e YouTube: escada de lances (Maximizar cliques → conversões → CPA desejado, portões, janela de 15 dias), campanha de fundo de funil com negativas em duas camadas e RSA, onde anunciar no YouTube e roteiro de anúncio em vídeo. Use para "Google Ads", "campanha de pesquisa", "estratégia de lance", "CPA desejado", "caiu depois que troquei", "em aprendizagem", "negativa", "YouTube Ads", "VSL". NÃO use para mídia multiplataforma (`ads`), projeção de CPA ou ROAS (`google-ads-ppc-math`), criativo em escala (`ad-creative`), vídeo que não é anúncio (`roteiro-video`), Meta (`meta-ads-operating-system`), a conta fechar (`arquitetura-de-receita`) nem a oferta (`offers`).

**Recebe:** oferta, intenção, público, conta, orçamento e conversões

**Entrega:** estrutura de campanha e decisões de otimização fundamentadas

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Escrita e linguagem** — `../roteador-de-skills/references/interfaces/linguagem.md`. Quando houver texto destinado a um público ou pessoa que assina.
- **Narrativa** — `../roteador-de-skills/references/interfaces/narrativa.md`. Quando houver progressão de argumento, história, ensino ou oferta.
- **Imagem e componentes visuais** — `../roteador-de-skills/references/interfaces/imagens.md`. Quando houver capa, fotografia, infográfico, carrossel ou visual de apoio.
- **Ambiente e ferramentas** — `../roteador-de-skills/references/interfaces/ambiente.md`. Antes de escolher conector, CLI, configuração ou agendador.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter URL rastreável e registro de campanha no padrão vigente → padrao-de-utm** (`propria:padrao-de-utm`). Entregue: estrutura de campanha e decisões de otimização fundamentadas; decisões, fontes, restrições e pendências preservadas. Localização: `../padrao-de-utm/SKILL.md`.
- **Se a decisão depender de medida ou comparação → dados-e-metricas** (`propria:dados-e-metricas`). Entregue: estrutura de campanha e decisões de otimização fundamentadas; decisões, fontes, restrições e pendências preservadas. Localização: `../dados-e-metricas/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Conferir promessa, políticas da plataforma, relação criativo-destino, rastreio e limites de gasto; separar briefing de ativação.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
