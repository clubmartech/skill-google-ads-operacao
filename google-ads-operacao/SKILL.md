---
name: google-ads-operacao
description: >-
  Operar Google Ads de Pesquisa e YouTube: escada de lances (Maximizar cliques → conversões →
  CPA desejado, portões, janela de 15 dias), campanha de fundo de funil com negativas em duas
  camadas e RSA, onde anunciar no YouTube e roteiro de anúncio em vídeo. Use para "Google Ads",
  "campanha de pesquisa", "estratégia de lance", "CPA desejado", "caiu depois que troquei", "em
  aprendizagem", "negativa", "YouTube Ads", "VSL". NÃO use para mídia multiplataforma (`ads`),
  projeção de CPA ou ROAS (`google-ads-ppc-math`), criativo em escala (`ad-creative`), vídeo que
  não é anúncio (`roteiro-video`), Meta (`meta-ads-operating-system`), a conta fechar
  (`arquitetura-de-receita`) nem a oferta (`offers`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `mercado.paises`, `mercado.idioma`, `mercado.moeda`, `mercado.segmento`, `mercado.modelo`, `oferta.produtos`, `oferta.preco_e_modelo`, `marca.tom_de_voz`, `marca.palavras_evitar`, `dados.metricas_norte`, `dados.analytics`, `dados.padrao_utm`, `ads.termos_do_negocio`, `ads.homonimos_negativos`, `ads.custo_aceitavel_por_cliente`, `ads.conversao_instrumentada`, `ads.pagina_de_destino`, `ads.dados_de_palavras`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa atual e ofereça gravar no arquivo (modelo em `references/contexto-do-projeto.md`). Nunca invente valores.

# Google Ads — o que decide, e o que nunca vai decidir

Metade dos erros com mídia de busca nasce de esperar que uma alavanca resolva um problema que não é dela.

Numa campanha de Rede de Pesquisa: **quem define o público é a palavra-chave. Quem estreita é a segmentação. Quem filtra é o anúncio. Quem converte é a página e, na venda consultiva, o comercial.** A estratégia de lance não entra em nenhuma dessas quatro etapas — ela só decide *como o seu dinheiro entra no leilão*.

As sete coisas que **nenhuma** estratégia de lance conserta: público errado, anúncio ou oferta ruim, produto confuso, site lento, comercial que não fecha, concorrente com oferta melhor, reputação queimada.

Antes de culpar o lance, isole a variável: *o que mais mudou na mesma semana?* — na conta (palavra, anúncio, orçamento, segmentação), fora da conta (site, hospedagem, preço, promoção) e no mundo (vendedor que saiu, concorrente novo, sazonalidade). Mudou só o lance, a leitura é limpa. Mudou o lance e mais três coisas, não há teste — há bagunça.

## Índice de referências

| A pergunta é… | Abra |
| --- | --- |
| "qual estratégia de lance usar / posso trocar / troquei e caiu" | [`references/escada-dos-lances.md`](references/escada-dos-lances.md) |
| "monta a campanha / quais palavras / quais negativas / exporta o CSV" | [`references/estrutura-de-campanha-pesquisa.md`](references/estrutura-de-campanha-pesquisa.md) |
| "onde anunciar no YouTube / que canais e vídeos" | [`references/youtube-ads-onde-anunciar.md`](references/youtube-ads-onde-anunciar.md) |
| "escreve o roteiro do vídeo do anúncio" | [`references/roteiro-de-anuncio-em-video.md`](references/roteiro-de-anuncio-em-video.md) |
| o que só vale para o seu projeto: termos do negócio que não viram negativa, homônimos, teto de custo, régua de voz do roteiro | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |

**Leia a referência antes de responder**, não de memória: os números (15 a 30 vendas, janela de 15 dias, orçamento de 2× a 10× o CPA) são o que dá valor à resposta, e errá-los custa mês de campanha.

## As três regras que valem em tudo aqui

**1. Conversão não é venda.** Cem pedidos de orçamento que não viraram nada são cem sinais de que o Google aprendeu a achar quem pede orçamento e não compra. Cem conversões e dez vendas significam **dez** de inteligência, não cem. Toda régua desta skill conta venda.

**2. Nenhum número desta skill se inventa.** Volume de busca, CPC e CPA estimados são **estimativas fundamentadas** e saem rotulados como tal, em faixa, nunca com casa decimal. "437.892" sem API é invenção; "100 mil–1 mi" é honesto.

**3. Mudar de degrau não é meta.** Existe campanha vendendo muito bem em Maximizar cliques que não deve sair de lá. Cada degrau só se justifica quando resolve um problema que o anterior não resolve. *Se você paga 1 por uma venda e aceitaria pagar 10 (mesma moeda), o incômodo de ainda estar em Maximizar cliques é ego, não análise.*

## O fluxo completo, quando o pedido é "monta a campanha"

1. **Negócio e concorrência** — leia o site; levante concorrentes diretos e por solução. Use [`pesquisa-de-mercado`](../pesquisa-de-mercado/SKILL.md) quando o nicho for desconhecido.
2. **Persona** — quem compra, a dor na linguagem dela, a objeção real. `pm-market-research:user-personas` faz isso; aqui só o que muda anúncio e palavra.
3. **Risco do nicho** — política do Google (saúde, financeiro, jurídico têm restrição), sazonalidade, ticket.
4. **Palavras de fundo de funil, intenção e negativas em duas camadas** → `references/estrutura-de-campanha-pesquisa.md`
5. **Agrupamento + 3 RSAs por grupo** → mesma referência
6. **Estratégia de lance de partida** → `references/escada-dos-lances.md` (campanha nova quase sempre nasce em Maximizar cliques **com teto de CPC definido**)
7. **Exportação** — CSV no layout do Google Ads Editor → mesma referência (inclui conferir AI Max, geração de textos e expansão de URL, ligados por padrão desde o Editor 2.14)
8. **Antes de escalar** — a conta fecha depois de comissão, refund e imposto? → [`arquitetura-de-receita`](../arquitetura-de-receita/SKILL.md); a operação aguenta o volume? → [`simulacao-de-consequencia`](../simulacao-de-consequencia/SKILL.md)

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Projeção de orçamento, CPA alvo, ROAS de equilíbrio, teste de sensibilidade | `google-ads-ppc-math` |
| Meta / Instagram | `meta-ads-operating-system`, `meta-creative-strategy` |
| Criativo e ângulo de anúncio em geral | `ad-creative`, `ads` |
| Escrever a oferta e a página | `offers`, `copywriting`, `cro` |
| Saber se o rastreamento está mentindo | `tracking-leak-detector`, `cross-platform-attribution` |
| Medir o efeito real da mídia | `incrementality-testing`, `ab-testing` |
| Palavra-chave do site e demanda orgânica | a skill de SEO e GEO |
| De onde sai o teto de CPA (conta de empresa) | [`arquitetura-de-receita`](../arquitetura-de-receita/SKILL.md) |

## Guard-rails

Analisar, planejar e escrever criativo: livre. **Nunca altere campanha, lance, orçamento ou anúncio em conta de produção** — entregue a recomendação e o CSV; quem aplica é o usuário. **Nunca invente prova, número, depoimento ou credencial** num roteiro ou anúncio: é passivo jurídico do anunciante, não criatividade. Nada aqui é recomendação de investimento.
