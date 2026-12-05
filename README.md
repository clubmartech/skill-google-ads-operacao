# google-ads-operacao

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Marketing e vendas**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Operar Google Ads de Pesquisa e YouTube: escada de lances (Maximizar cliques → conversões → CPA desejado, portões, janela de 15 dias), campanha de fundo de funil com negativas em duas camadas e RSA, onde anunciar no YouTube e roteiro de anúncio em vídeo.

**Quando usar.** Use para "Google Ads", "campanha de pesquisa", "estratégia de lance", "CPA desejado", "caiu depois que troquei", "em aprendizagem", "negativa", "YouTube Ads", "VSL".

**Quando não usar.** NÃO use para mídia multiplataforma (`ads`), projeção de CPA ou ROAS (`google-ads-ppc-math`), criativo em escala (`ad-creative`), vídeo que não é anúncio (`roteiro-video`), Meta (`meta-ads-operating-system`), a conta fechar (`arquitetura-de-receita`) nem a oferta (`offers`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Tenha a conta, o evento de conversão e o custo aceitável por cliente definidos antes de pedir mudança de lance.
2. Peça a estrutura de campanha de pesquisa ou a análise de em que degrau de lance a conta está.
3. Revise o CSV gerado no editor da plataforma antes de importar.
4. Suba um degrau de lance só com as vendas exigidas pela régua da skill.

## Exemplo

**Pedido ao agente:**

> Sou dentista em Bogotá e quero começar no Google Ads de pesquisa com 15 USD por dia. Monta a campanha.

**O que você recebe:**

Palavras de fundo de funil por serviço, negativas em duas camadas e grupos por intenção.
Três anúncios responsivos por grupo, dentro dos limites de caracteres.
Conta de coerência: cliques por dia esperados com esse orçamento e aviso se forem poucos.
CSV para importação e lance inicial por maximizar cliques até haver vendas registradas.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  escada-dos-lances.md
  estrutura-de-campanha-pesquisa.md
  interface.md
  roteiro-de-anuncio-em-video.md
  youtube-ads-onde-anunciar.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `mercado.paises` | ex.: Brasil; Portugal; México; Estados Unidos |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `mercado.moeda` | ex.: BRL, EUR, MXN, USD |
| `mercado.segmento` | ex.: educação, SaaS B2B, varejo, saúde |
| `mercado.modelo` | B2B, B2C ou B2B2C |
| `oferta.produtos` | lista curta com nome e para quem |
| `oferta.preco_e_modelo` | assinatura, venda única, serviço, freemium… |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `marca.palavras_evitar` | termos que a marca não usa |
| `dados.metricas_norte` | 1 a 3 métricas que decidem |
| `dados.analytics` | ex.: GA4, Matomo, Plausible |
| `dados.padrao_utm` | link para o registro de campanhas, se houver |
| `ads.termos_do_negocio` | ver `references/contexto-do-projeto.md` da skill |
| `ads.homonimos_negativos` | ver `references/contexto-do-projeto.md` da skill |
| `ads.custo_aceitavel_por_cliente` | ver `references/contexto-do-projeto.md` da skill |
| `ads.conversao_instrumentada` | ver `references/contexto-do-projeto.md` da skill |
| `ads.pagina_de_destino` | ver `references/contexto-do-projeto.md` da skill |
| `ads.dados_de_palavras` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-google-ads-operacao
cd skill-google-ads-operacao
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `google-ads-operacao` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`arquitetura-de-receita`](https://github.com/clubmartech/skill-arquitetura-de-receita)
- [`dados-e-metricas`](https://github.com/clubmartech/skill-dados-e-metricas)
- [`padrao-de-utm`](https://github.com/clubmartech/skill-padrao-de-utm)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`simulacao-de-consequencia`](https://github.com/clubmartech/skill-simulacao-de-consequencia)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
