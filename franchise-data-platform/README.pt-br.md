[Read in English](README.md)

# Plataforma de dados de uma rede de franquias

> Código privado de uma empresa brasileira de franquias de restaurantes onde atuo como prestador de serviço (PJ). Este texto foi escrito para publicação: identificadores e números de negócio ficaram de fora e as contagens estão arredondadas. A plataforma e este texto foram construídos em par com uma IA e com fluxos multiagentes: [como eu trabalho com IA](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.pt-br.md), página que também explica as marcas "medido" e "relatado" usadas abaixo.

## Resumo

Uma plataforma de dados em produção para uma rede de franquias de restaurantes: pipelines agendados em Python coletam dados de pedidos, marketing e chamados e os combinam com dados de CRM e de ponto de venda que terceiros entregam no mesmo banco PostgreSQL. Ela publica tabelas, as críticas com conferência.
Ela atende três públicos: times de negócio que leem planilhas atualizadas por agenda, analistas com acesso só de leitura a uma camada curada (nova, uma base até agora) e o painel da fila de chamados do próprio time de dados e TI.
O difícil é a confiança, não o volume: muitas fontes que chegam atrasadas ou mudam sem aviso alimentam números usados para decidir.

**Três escolhas de desenho e o preço de cada uma** (detalhes abaixo): um processo orquestrador numa única VM, simples de operar mas um único domínio de falha; cargas idempotentes, várias delas relendo os últimos dias, de modo que os buracos se consertam ao custo de trabalho repetido; planilhas como camada de entrega, fortes na adoção e sustentadas por uma disciplina rígida de escrita.

## Arquitetura

```mermaid
flowchart LR
  subgraph SRC["Fontes que a plataforma coleta"]
    S1["Dois marketplaces de delivery"]
    S2["SaaS de pedidos online"]
    S4["SaaS de chamados"]
    S6["Arquivos públicos de endereços do censo<br/>e planilhas de referência"]
  end
  subgraph EXT["Entregues por terceiros"]
    S3["Carga de um fornecedor de CRM"]
    S5["Dados de ponto de venda"]
  end
  COL["Coletores e cargas em Python,<br/>um por domínio"]
  subgraph DB["Um banco PostgreSQL"]
    D1["Schema por fonte"] --> D2["Schemas derivados"]
    D1 --> D3["Bases novas:<br/>bronze / silver / gold"]
  end
  subgraph OUT["Entrega"]
    O1["Abas de planilha"]
    O2["Painel de chamados"]
    O3["Camada gold só de leitura"]
  end
  SRC --> COL --> DB --> OUT
  S3 -->|enviada pelo fornecedor| DB
  S5 -->|ELT externo| DB
  subgraph OPS["Operação"]
    P1["Um processo orquestrador<br/>numa VM na nuvem"]
    P2["Verificações de qualidade"]
    P3["Alertas por e-mail"]
    P4["Ciclo de deploy: push na main,<br/>a VM se atualiza sozinha"]
  end
  P1 -.->|executa| COL
  DB -.->|conferido por| P2
  P2 -.->|trava de publicação bloqueia em falha crítica| OUT
  P1 --> P3
  P2 --> P3
  P4 -.->|reinicia| P1
```

## Meu papel

Eu defino o escopo e as prioridades, tomo as decisões de desenho e de entrega e fico com as ações privilegiadas e irreversíveis, como aprovar cada publicação em produção. O par de IA escreve a maior parte do código e também toca boa parte da operação de rotina (auditoria de abertura, checklist de manutenção, diagnóstico de falhas) sob a minha direção. Eu defino o critério de aceite e peço evidência antes de aceitar um resultado; login e envio são comigo.

## Três escolhas de desenho e seus custos

### (a) Um processo orquestrador numa única VM

Um processo registra todos os deployments, o que é simples de operar: uma coisa para publicar, uma coisa para vigiar. A alternativa usual seria pools de workers ou um container por fluxo. O preço é um único domínio de falha. Um import quebrado ou uma máquina parada interrompe todas as agendas, e é por isso que o deploy tem travas ([f](#decisões-menores)).

### (b) Cargas idempotentes que consertam os próprios buracos

As cargas são upserts por chave natural, apagar e inserir por janela ou recarga completa, e vários coletores releem os últimos dias; nesses, a rodada seguinte conserta um dia que falhou. A alternativa usual seria carga só de inserção, com reprocessamento manual. O custo: cada execução refaz trabalho e gasta mais chamadas e gravações, e uma correção mais antiga que a janela ainda pede reprocessamento explícito. Fotografias de um instante não podem ser recoletadas; são restauradas a partir do banco (ver o incidente 2).

### (c) Planilhas como camada de entrega

A planilha ganha na adoção, porque os times de negócio já trabalham nela; a alternativa usual seria uma ferramenta de BI. Ela também traz limites duros: um teto de células que conta a grade vazia já alocada, gravação fora da grade que falha e uma cota de escrita dividida entre todos os publicadores. O que torna isso sustentável é uma disciplina de escrita aplicada a todo publicador novo ou revisado: crescer a grade antes de gravar, ajustar o tamanho depois, dividir os blocos pela quantidade de células, repetir só em erro transitório, fazer o fluxo falhar quando um bloco falha várias vezes e, para a aba que falhou, uma ferramenta que a reconstrói a partir do banco.

## Decisões menores

- **(d) Fuso horário explícito em toda agenda.** O orquestrador assume UTC por padrão, então um único helper monta todos os crons com o fuso local e nenhuma agenda é escrita sem ele.
- **(e) A configuração é carregada logo antes de conectar.** Todos os fluxos dividem um processo e, com ele, um ambiente global. No código da minha área, toda função que abre conexão recarrega a própria configuração logo antes de conectar, e o entrypoint restaura o ambiente compartilhado depois de importar os fluxos.
- **(f) Deploy que se atualiza sozinho, com travas, em vez de um serviço de CI/CD.** A VM percebe o push na main, atualiza o ambiente quando necessário, aborta o reinício se o entrypoint não importa sem erro, registra o commit que está de fato no ar e compara a prontidão com uma linha de base tirada antes do reinício. Regra de entrega: um fluxo só conta como entregue depois da primeira execução concluída na VM.
- **(g) Convenção medalhão com conferência.** Adotada há pouco para bases novas; a base de distância de entrega é a primeira. Cada carga grava uma tabela de conferência e falha quando as contagens entre camadas não fecham. As camadas curadas não carregam identificadores diretos de cliente, e os analistas leem só a gold.

## Escala

- Cerca de 50 deployments agendados num único processo orquestrador (Prefect), cada um com cron e fuso horário explícito (medido, arredondado).
- Agendas que vão de 15 em 15 minutos até mensais (medido).
- Cerca de seis integrações externas (relatado).

## "O job rodou" não é "o dado está certo"

Uma execução concluída só prova que o job rodou. Quatro mecanismos conferem o dado em si:

- Suítes de expectativas (Great Expectations) com limites calibrados no histórico medido: grão único, componentes que somam o total, faixa diária plausível, piso de cobertura.
- Conferência da soma diária contra o fechamento mensal oficial.
- Sentinelas de frescor que mandam e-mail quando o dia mais recente de uma tabela está velho demais. Fonte atrasada gera alerta, mas não faz o pipeline falhar.
- Uma trava de publicação com nove expectativas, de severidade crítica ou de aviso. Falha crítica bloqueia a publicação e faz o fluxo falhar.

## Ciência de dados aplicada dentro da plataforma

Os nomes de campanha chegam como texto livre e eram classificados à mão em campanha e categoria. Nomes novos apareciam o tempo todo e as convenções de classificação mudavam, o que deixava linhas sem rótulo nos relatórios. Um classificador pequeno, sem dependências pesadas, hoje rotula os nomes novos em cascata:

```mermaid
flowchart LR
  N["Nome novo de campanha"] --> A{"Nome normalizado<br/>idêntico?"}
  A -->|sim| L["Rótulo + confiança calibrada"]
  A -->|não| B{"Assinatura de componentes,<br/>com backoff?"}
  B -->|sim| L
  B -->|não| C["Voto: vizinhos por n-gramas<br/>de caracteres<br/>e Naive Bayes"]
  C --> L
```

A confiança é calibrada contra o acerto observado, e rótulos recentes pesam mais que os antigos. A avaliação anda para frente no tempo: treina com os meses passados e testa nos nomes que só aparecem depois. Linhas revisadas por uma pessoa nunca são sobrescritas e viram dado de treino.

Uma segunda base estima a distância das entregas: centro de cada CEP calculado a partir de arquivos públicos de endereços do censo e distância haversine do centro até a loja. A documentação dela tem uma seção de "limites conhecidos" que diz onde a cobertura é parcial.

## Incidentes que moldaram o desenho

1. **As agendas pararam enquanto a máquina parecia saudável.** Sintoma: nenhum pipeline rodou por dias, e a tarefa agendada na VM continuava aparecendo como em execução. Causa: uma dependência faltando quebrou o import do entrypoint, onde todos os deployments são registrados. Proteção: o deploy com travas de ([f](#decisões-menores)) e uma definição de saúde que exige três sinais: deployments prontos, o horário do último polling do orquestrador avançando e uma execução concluída.
2. **Uma aba de planilha ficou para trás de um banco correto.** Sintoma: uma aba ficou sem cerca de uma semana de linhas, com o banco completo. Causa: a gravação caiu fora da grade alocada. Proteção: a disciplina de escrita de ([c](#c-planilhas-como-camada-de-entrega)).

As durações são as relatadas nas notas de incidente do projeto. As duas correções foram implementadas com o par de IA. A trava de import depois cumpriu o papel dela: recusou um reinício quando um arquivo renomeado quebrou um import.

## Limites de hoje e o que eu construiria em seguida

Estas são lacunas de hoje. Modelagem SQL-first também é o primeiro item do meu [roadmap](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/ROADMAP.pt-br.md), onde pretendo mostrá-la num projeto aberto.

- Testes automatizados e CI em volta dos pipelines, para pegar uma regressão antes da primeira execução na VM.
- Ambientes reproduzíveis: uma dependência faltando causou o incidente 1.
- Um caminho de homologação, para que uma mudança não encontre primeiro os dados de produção.
- Modelagem SQL-first (transformações em SQL versionado) nas camadas derivadas, para que sejam versionadas e testáveis.

Não há nada para executar aqui: o código é privado. O trabalho público e executável está nos links do perfil.

---

Mais: [estudo de caso do chatbot de suporte a franqueados](../franchisee-support-chatbot/README.pt-br.md) · [como eu trabalho com IA](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.pt-br.md)
