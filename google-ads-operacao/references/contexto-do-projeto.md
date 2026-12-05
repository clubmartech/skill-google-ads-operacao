# Contexto do projeto — campos usados por `google-ads-operacao`

Lidos de `CONTEXTO-DO-PROJETO.md` (ou do caminho em `CONTEXTO_PROJETO`). Modelo completo em `_contrato/CONTEXTO-DO-PROJETO.modelo.md`. Campo ausente: pergunte só o que a tarefa atual exige e ofereça gravar.

| Campo | Para que serve aqui | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `mercado.paises` | define o mercado do leilão, o idioma das palavras e as políticas de anúncio aplicáveis | Portugal; México | sim, para montar campanha |
| `mercado.idioma` | idioma de palavras-chave, anúncios e canais do YouTube | pt-PT, es-MX | sim |
| `mercado.moeda` | moeda de orçamento, CPC e CPA | EUR, MXN | sim |
| `mercado.segmento` | risco de política do nicho (saúde, financeiro, jurídico) e faixa de CPC | clínica odontológica; SaaS B2B | sim |
| `mercado.modelo` | B2B ou B2C: muda ciclo, conversão e janela de leitura | B2B | recomendado |
| `oferta.produtos` / `oferta.preco_e_modelo` | agrupamento (1 solução = 1 campanha), ticket e critério de "venda" da régua dos degraus | "implante dentário, a partir de 900 EUR" | sim |
| `marca.tom_de_voz` / `marca.palavras_evitar` | régua de voz do roteiro em vídeo e dos anúncios | "a gente, direto, sem jargão" | opcional |
| `dados.metricas_norte` | qual conversão conta como venda e qual CPA importa | "consulta agendada e comparecida" | recomendado |
| `dados.analytics` | de onde vem a conversão importada ao Google Ads | GA4 | recomendado |
| `dados.padrao_utm` | registro de campanhas para links fora do anúncio | link da planilha de campanhas | opcional |
| `ads.termos_do_negocio` | termos da lista universal de negativas que **não** podem virar negativa neste negócio | escola: "curso", "aula"; RH: "vaga" | recomendado |
| `ads.homonimos_negativos` | nomes e termos de outras empresas/lugares com o mesmo nome que sujam a busca | "engenharia", "<cidade homônima>" | recomendado |
| `ads.custo_aceitavel_por_cliente` | teto de CPA/CAC decidido (vem de `arquitetura-de-receita`) | 60 EUR por consulta compareceu | recomendado |
| `ads.conversao_instrumentada` | o evento de conversão está medindo venda ou só lead? sim/não e qual | "sim: compra no checkout" | recomendado |
| `ads.pagina_de_destino` | URL pública da oferta (existe, carrega, mede conversão) | `https://exemplo.com/oferta` | sim, para importar |
| `ads.dados_de_palavras` | exportação existente de volume e CPC (com data e moeda), usada antes de estimar | `dados/palavras-2026-03.csv` | opcional |

## Sem o campo

- Sem `mercado.*` ou `oferta.*`: o plano de campanha não é montado; pergunte país, idioma, moeda e o que se vende.
- Sem `ads.conversao_instrumentada` ou `ads.pagina_de_destino`: o plano sai, **a importação não** (campanha sem conversão medida nem página existente só gasta). Diga isso na entrega.
- Sem `ads.custo_aceitavel_por_cliente`: estime em faixa a partir de ticket e margem (`arquitetura-de-receita`) e rotule como estimativa.
- Sem `ads.termos_do_negocio`: use a lista universal de negativas **e pergunte** se algum termo dela faz parte do negócio antes de entregar.
- Sem `ads.dados_de_palavras`: estimativas rotuladas, em faixa.

## Rastreio

O Google Ads atribui pelo `gclid`. UTM manual só vale em link fora do anúncio, no padrão da skill `padrao-de-utm`, com a URL entrando no registro de campanhas do projeto.

## Antes de planejar: o que precisa existir

Quatro pré-requisitos conferidos em fonte do projeto, não de memória: conta do Google Ads documentada, evento de conversão instrumentado, teto de custo por cliente decidido e página de destino publicada com a oferta. Sem eles, o plano sai e a importação não.
