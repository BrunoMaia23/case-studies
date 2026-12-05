[Read in English](README.md)

# Bot de suporte ao franqueado

Lógica de conversa, passagem para humano e entrega de um bot de suporte ao franqueado, feita no PostgreSQL com a ferramenta low-code como adaptador fino. Os assuntos principais: escritas em sistemas externos que podem dar timeout depois de surtir efeito, disputa entre bot e humano, e um ambiente de teste que não alcança produção por construção.

Ir para: [uma escrita que dá timeout depois de surtir efeito](#a-uma-escrita-pode-dar-timeout-depois-de-já-ter-surtido-efeito) · [disputa entre bot e humano](#b-o-bot-nunca-pode-falar-depois-que-uma-pessoa-assume) · [um ambiente de teste que não alcança produção](#c-provar-que-o-ambiente-de-teste-não-alcança-produção-pessoas-reais-nem-apis-pagas)

> **Situação: build de homologação interna (pré-produção), apresentada numa demonstração interna.**
> - Canal de mensagens e sistema de chamados: simulados dentro da própria pilha; não existe adaptador testado para um canal real.
> - Modelo de linguagem: nenhum é chamado; o ponto de extensão é um stub e a IA fica desligada por configuração.
> - Uso: nunca foi usado por franqueados reais; o piloto nunca foi liberado.
> - Autoria e evidência: código, testes e documentos foram escritos por um assistente de IA trabalhando como meu par de engenharia, sob a minha direção ([como eu trabalho com IA](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.pt-br.md)); os resultados são os relatados pelos documentos do projeto, não executados de novo para este texto.
> - Código privado de uma empresa brasileira de franquias de restaurantes onde atuo como prestador de serviço (PJ). Este texto foi escrito para publicação: identificadores, fornecedores e números de negócio ficaram de fora.

**Código:** privado; esta página é o único material público. Não há nada para clonar ou executar.

## O que ele faz

O franqueado escreve para um número de suporte. O bot identifica a pessoa e a loja pelo telefone, agrupa mensagens seguidas, confirma um resumo e então abre um chamado ou acrescenta a um chamado aberto.
Ele repassa as respostas públicas do time de suporte e se cala assim que fica registrado que uma pessoa assumiu.
O time trabalha por um painel do operador: assumir, responder, conferir escritas incertas, resolver e concluir.

## Arquitetura

```mermaid
flowchart LR
  CH["Canal de mensagens<br/>(simulado nesta build)"] -->|webhook| AD["Adaptador do canal<br/>(fluxo low-code)"]
  AD -->|evento canônico versionado| IN
  subgraph PG["PostgreSQL: o domínio"]
    IN["Entrada durável<br/>(deduplicação por id do evento)"] --> DOM["Máquinas de estado:<br/>conversa, controle, chamado"]
    DOM --> OB["Outbox transacional"]
  end
  OB --> DI["Despachante<br/>(fluxo agendado)"]
  DI -->|portão de efeitos| CH
  DI -->|portão de efeitos| TK["API de chamados<br/>(simulada nesta build)"]
  PO["Leitor por polling<br/>(checkpoint + sobreposição)"] -->|leitura pelo portão de efeitos| TK
  PO --> DOM
  DOM --> PA["Painel do operador"]
  PA -->|assumir, responder, conferir| DOM
```

**Adaptador fino, banco gordo.**

As regras de negócio ficam no PostgreSQL; a ferramenta low-code só recebe webhooks, converte a entrada num evento canônico versionado, chama funções SQL e faz chamadas HTTP. Mudança de estado e intenção de envio são gravadas na mesma transação. Um canal novo deve pedir só um adaptador novo (não testado: nenhum adaptador para um canal real foi testado). As definições dos fluxos são geradas por código, nunca editadas à mão.

## Meu papel

Os documentos do projeto registram a divisão assim: eu decidi (escopo, travas de segurança e a autorização de uma validação de escrita real num registro de teste); o assistente de IA construiu. Eu defini o critério de aceite e pedi evidência antes de aceitar um resultado.

## Três problemas difíceis

### (a) Uma escrita pode dar timeout depois de já ter surtido efeito

**Problema.** O bot não pode supor que a escrita externa é idempotente, então repetir às cegas depois de um timeout pode abrir um chamado duplicado.

**Desenho.** Outbox transacional com um status explícito de INDETERMINADO e um marcador de referência visível em todo chamado e todo comentário do bot. Um erro do servidor numa escrita de chamado dispara uma conferência; o item só é reenviado se o marcador não estiver lá. Depois de um timeout ou de uma queda no meio do envio, nada é repetido automaticamente: um operador pede a conferência. Mensagem enviada ao canal não tem como ser conferida, então uma pessoa decide.

```mermaid
stateDiagram-v2
  state "Conferência (uma fase da linha)" as Conferencia
  state "Na fila" as NaFila
  state "Em envio" as EmEnvio
  state "Concluído" as Concluido
  state "Descartado" as Descartado
  [*] --> NaFila : intenção gravada junto com a mudança de estado
  NaFila --> EmEnvio : reivindicada sob a trava da conversa
  NaFila --> Descartado : uma pessoa assumiu
  EmEnvio --> Concluido : aceito
  EmEnvio --> NaFila : limite de requisições ou erro do servidor do canal, nova tentativa com espera progressiva e aleatória
  EmEnvio --> Recusado : recusado (4xx), ou limite de tentativas por limite de requisições / erros do canal
  EmEnvio --> Conferencia : erro do servidor numa escrita de chamado
  EmEnvio --> Indeterminado : timeout, erro de rede, reserva vencida, ou escrita de chamado no limite de tentativas após erros do servidor
  Conferencia --> Concluido : marcador encontrado
  Conferencia --> NaFila : conferência automática, marcador ausente
  Conferencia --> Indeterminado : conferência do operador não achou nada, ou a conferência segue falhando
  Indeterminado --> Conferencia : operador pede a conferência
  Indeterminado --> NaFila : reprocesso do operador (chamado: só depois de uma conferência sem resultado; canal: o operador decide)
  Recusado --> NaFila : reprocesso do operador
```

**Como é testado.** O simulador injeta limite de requisições, erros do servidor e timeouts que acontecem antes ou depois de a escrita surtir efeito; os casos verificam que há um único chamado e nenhuma repetição às cegas (só contra o simulador).

### (b) O bot nunca pode falar depois que uma pessoa assume

**Problema.** Uma pessoa pode assumir a conversa no mesmo instante em que uma resposta automática é decidida; reinício ou temporizador nunca podem devolver o controle ao bot.

**Desenho.** A passagem para o humano e o despacho são serializados em uma única trava de linha da conversa. Cada mudança de controle incrementa um contador de versão, gravado nas saídas em fila e conferido de novo na hora de reivindicar; saída automática defasada é cancelada. Só uma ação explícita do operador devolve o controle. Uma saída cujo envio já tinha começado não pode ser desfeita; a auditoria a marca como enviada durante a passagem.

**Como é testado.** Um caso segura aberta a transação em que a pessoa assume e verifica que nada é despachado até ela terminar. Outro roda disputas reais repetidas entre duas threads e verifica, por uma sequência global de decisões, que nenhuma decisão de despacho vem depois de uma pessoa assumir. Um terceiro reinicia o contêiner dos fluxos e verifica que o silêncio continua.

### (c) Provar que o ambiente de teste não alcança produção, pessoas reais nem APIs pagas

**Problema.** "A gente só aponta para o simulador" é uma convenção, não uma prova.

**Desenho.** O motor de fluxos e o banco rodam numa rede de contêineres sem rota para fora; o gateway publica só o painel e um endpoint de saúde, em loopback. Todo destino usado pelo despachante e pelo leitor vem de um único portão em SQL, leitura inclusive: ele aceita uma lista curta de destinos internos e recusa tudo quando falta uma configuração obrigatória ou uma trava de segurança está fora do valor seguro. Não existe na pilha credencial de nenhum sistema externo real.

**Como é testado.** Os casos tentam alcançar hosts públicos de dentro dos contêineres, colocam configuração insegura ou um endereço externo, varrem os fluxos exportados atrás de segredo, nó de IA e destino externo e, no fim, verificam que só o simulador recebeu chamadas.

## Outras notas de desenho

- **Identidade a partir de telefones brasileiros.** Um normalizador único, usado por todos os fluxos, distingue pelo tamanho o código do país de um DDD idêntico, nunca inventa DDD e devolve motivos de recusa tipados; dois números casam quando são iguais ou diferem só pelo nono dígito do celular. Pessoa, loja e telefone são relações de muitos para muitos, e ambiguidade vai para uma escolha de loja validada ou para a triagem por uma pessoa.
- **Sincronização do cadastro como snapshot atômico.** A carga é rejeitada, mantendo o snapshot anterior, quando vem incompleta, vazia ou encolhe de forma brusca; cadastro vencido bloqueia a abertura de chamado.
- **Respostas por polling com checkpoint.** Janela de sobreposição, chaves estáveis de evento, checkpoint que só avança depois de tudo persistido e nota privada tratada com falha fechada: na dúvida, um comentário não é repassado.

## Como testar low-code

A lógica pode ser chamada como funções SQL, o tempo vem de uma tabela de relógio que os testes ajustam, e os agendadores podem ser desligados para que os próprios testes disparem o despachante e o leitor. Um harness em Python, só com a biblioteca padrão, exercita os fluxos reais; um dos casos reinicia de verdade o contêiner dos fluxos.

O arquivo do harness define mais de 80 casos automatizados; muitos passam de ponta a ponta pelos fluxos reais, outros chamam as funções SQL diretamente. Os documentos do projeto registram que a primeira execução completa não passou: parte das falhas era defeito do produto, parte era suposição errada dos testes; as duas foram corrigidas, e os documentos registram depois todos os casos aprovados numa pilha recriada do zero. Uma matriz de aceite marca cada requisito como verificado ou apenas simulado, e registra o que foi só relatado ou não testado.

## Travas antes de qualquer modelo

As restrições foram construídas e testadas antes de qualquer modelo ser conectado. Texto de mensagem é sempre dado. Um modelo futuro só poderá propor um assunto e uma confiança, por um validador que aceita exatamente esses dois campos, com o assunto de uma lista permitida; qualquer outra coisa cai nas regras determinísticas. Um teste troca o stub por uma sugestão maliciosa com campos a mais (outra loja, uma ação de "encerrar") e verifica que ela é descartada. Identidade, encaminhamento, escrita, encerramento e transferência são sempre decididos por código.

## Revisão independente por IA

Dois subagentes revisores (QA e segurança) leram apenas o código, sem acesso ao servidor e sem conclusão prévia, e trouxeram cerca de 40 achados. Os críticos e altos foram corrigidos, cada um com teste; os demais foram corrigidos ou registrados como limitação. O próprio registro da revisão diz que ela não prova ausência de defeitos.

## Limites desta build

- Não houve tráfego real; escritas reais no sistema de chamados foram validadas só em registros de teste, e a maior parte do comportamento da API real é simulada.
- Uma resposta escrita direto no sistema de chamados só é percebida no ciclo seguinte de polling; uma mensagem automática aceita nesse intervalo não pode ser desfeita.
- Não houve teste de carga: a latência foi medida com uma conversa por vez.
- Não há CI: a suíte é executada à mão.
- Não há prompts, conjunto de avaliação nem custo de tokens medido. O projeto de avaliação do [roadmap](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/ROADMAP.pt-br.md) existe para fechar essa lacuna.

---

Mais: [estudo de caso da plataforma de dados](../franchise-data-platform/README.pt-br.md) · [como eu trabalho com IA](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.pt-br.md)
