[English](README.md)

# Estudos de caso

Estudos de caso escritos sobre sistemas privados do meu trabalho: o problema, as decisões e seus prós e contras, com a situação real de cada estudo informada logo no início. Só texto e diagramas; este repositório não tem código.

## Como ler
- A empresa aparece como "uma empresa brasileira de franquias de restaurantes". O código é dela e continua privado.
- Os textos foram escritos para publicação: identificadores e números de negócio ficaram de fora, e as contagens estão arredondadas.
- Os números trazem o rótulo **medido** (contado na fonte quando o texto foi escrito) ou **relatado** (consta nos documentos do projeto; não foi reexecutado); veja [Como eu trabalho com IA](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.pt-br.md).

## Estudos
| Estudo | O que mostra | Situação |
|---|---|---|
| [Plataforma de dados das franquias](franchise-data-platform/README.pt-br.md) | Pipelines agendados de várias fontes, cargas idempotentes, verificações de qualidade e um portão de publicação que bloqueia em falha crítica, deploy condicionado a checagens | Em produção |
| [Chatbot de suporte aos franqueados](franchisee-support-chatbot/README.pt-br.md) | Outbox transacional, passagem do bot para o atendimento humano, ambiente de teste seguro por construção, guardrails prontos antes de qualquer modelo | Versão interna de teste (homologação, pré-produção) em canal de mensagens simulado. Nenhuma chamada a modelo de linguagem, nunca usada por franqueados reais; apresentada numa demonstração interna |

Construído em par com uma IA (Claude Code) e com fluxos multiagentes de revisão. Como o trabalho foi dividido: [Como eu trabalho com IA](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.pt-br.md).

Voltar ao [perfil](https://github.com/BrunoMaia23).
