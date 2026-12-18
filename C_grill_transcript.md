# Transcript da sessão de grilling (/grill-me no Claude Code)

> **Sessão:** 18/12/2026, Claude Code (Claude Opus 5.5), skill `grilling`.
> **Entrada:** `B_relatorio_assistente_v3.md`.
> **Comando:** `/grilling Service Blueprint AS-IS da jornada "Emissão do passaporte comum pela Polícia Federal", com contexto em B_relatorio_assistente_v3.md, pela metodologia de Shostack (camadas, linhas divisórias e fail points). Uma pergunta por vez, em português, mínimo de 6 rodadas.`
> **Formato:** cada rodada traz a pergunta do Claude, a recomendação (➡️) e a resposta da aluna, copiadas sem edição.

---

## Rodada 1: onde a jornada começa

❓ **Q1 - Quais etapas entram no blueprint?** O professor pede pelo menos 5, na ótica do cidadão, e lembra que a jornada começa em casa, não no balcão. A pesquisa encontrou estas:

| Etapa | O que o cidadão faz |
|---|---|
| E0 | Percebe que vai precisar de passaporte |
| E1 | Prepara os documentos |
| E2 | Entra no gov.br e preenche o formulário |
| E3 | Paga a taxa |
| E4 | Agenda o atendimento |
| E5 | Comparece ao posto da PF |
| E6 | Aguarda a produção |
| E7 | Retira o passaporte |

- **(a) Começar em E1, com 7 etapas:** ele ainda está em casa, e já há contato com o serviço, pelos sites da PF e do gov.br.
- **(b) Começar em E0, com 8 etapas:** mostra o motivo da viagem, mas a coluna fica quase vazia, porque a PF ainda não participa.

➡️ Recomendo a **(a)**, com a necessidade da viagem citada só como gatilho, antes da primeira coluna.

Responda com a sua escolha e, se puder, o motivo em uma frase. Se você já tirou passaporte, conte também como começou: isso deixa o blueprint mais seu.

**Resposta da aluna:** Ao perceber a necessidade

**Decisão 1:** (b) a jornada começa em E0, quando o cidadão percebe a necessidade, e tem 8 etapas (E0 a E7).

## Rodada 2: quem é o cidadão

❓ **Q2 - Qual cidadão o blueprint acompanha?** O caminho no posto da PF muda conforme a pessoa, e um blueprint que tenta mostrar todos os casos fica ilegível.

- **(a) Adulto tirando o primeiro passaporte, prazo normal:** passa pelo atendimento completo. O atendente da PF confere os documentos, coleta foto e digitais, e os sistemas consultam as bases eleitoral e militar.
- **(b) Adulto renovando, prazo normal:** se as digitais já estão no SINPA (o sistema de passaportes da PF) e os dados não mudaram, o atendimento simplificado é obrigatório e dispensa apresentar documentos. Parte do bastidor some do desenho.
- **(c) Pai ou mãe pedindo para um filho menor:** acrescenta a autorização dos genitores e a conta gov.br da criança, ponto que a PF ainda não explica bem.

➡️ Recomendo a **(a)**. É o caso que passa por todas as camadas e revela mais pontos de falha. Renovação, menor de idade e urgência entram como notas de desvio, fora das colunas principais.

Qual você escolhe, e por quê? Se o seu caso ou o de alguém próximo foi diferente, conte: pode mudar a escolha.

**Resposta da aluna:** Adulto, 1º passaporte

**Decisão 2:** (a) adulto tirando o primeiro passaporte, no prazo normal. Renovação, menor e urgência ficam como notas de desvio.

## Rodada 3: a Linha de Visibilidade

❓ **Q3 - No posto da PF, de que lado da linha ficam as consultas aos sistemas?** Esta é a decisão central do blueprint: a linha separa o que o cidadão vê do que fica oculto. Na etapa E5, ele está diante do atendente, que confere os documentos e coleta foto e digitais. Ao mesmo tempo, o atendente usa sistemas cuja tela o cidadão não vê:

- **SINPA:** o sistema de passaportes da PF, que registra o pedido;
- **STI-MAR:** os alertas de tráfego internacional;
- **AFIS:** a comparação das digitais;
- **bases eleitoral e militar:** a situação do cidadão com a Justiça Eleitoral e o Serviço Militar.

As opções são:

- **(a) Consultas no bastidor:** o atendente, a conferência dos documentos e a coleta ficam visíveis. As consultas e a análise de um alerta ficam abaixo da linha.
- **(b) Tudo na parte visível:** como acontece no guichê, na frente do cidadão, conta como uma ação só.

➡️ Recomendo a **(a)**. O cidadão percebe a espera, mas não sabe o que está sendo consultado nem por que o pedido travou. A pesquisa também não encontrou quem analisa um alerta, e a opção (b) esconderia essa lacuna.

Qual você escolhe, e por quê?

**Resposta da aluna:** No bastidor

**Decisão 3:** (a) atendente, conferência de documentos e coleta biométrica ficam no Frontstage; consultas a SINPA, STI-MAR, AFIS e bases eleitoral e militar, e a análise de alerta, ficam no Backstage.

## Rodada 4: a Linha de Interação Interna

❓ **Q4 - Em que camada fica a Casa da Moeda?** Abaixo do que o cidadão vê ainda há outra linha, que separa quem executa o serviço (Backstage) de quem dá apoio (Processos de Suporte). A Casa da Moeda é o caso mais difícil: ela fabrica, personaliza e distribui a caderneta, mas é outra organização, contratada pela PF.

- **(a) Processos de suporte:** o bastidor fica só com a PF: o atendente fora da vista do cidadão, o gestor do posto, que cuida da agenda, e o registro no SINPA. Quem é de fora vai para o suporte: Casa da Moeda, login gov.br, PagTesouro e bancos (pagamento), Justiça Eleitoral e Serviço Militar (que mantêm as bases consultadas).
- **(b) Bastidor:** a Casa da Moeda faz a parte principal da etapa E6, então entra como executora, junto com a PF.

➡️ Recomendo a **(a)**. O critério fica simples: PF no bastidor, terceiros no suporte. Também deixa visível a passagem da PF para a Casa da Moeda, e a pesquisa não encontrou publicado como os dados são enviados nem como o posto recebe as cadernetas.

Uma ressalva: as telas do gov.br e do pagamento, que o cidadão usa, continuam na parte visível. Só o que roda por trás delas vai para o suporte.

Qual você escolhe, e por quê?

**Resposta da aluna:** Processos de suporte

**Decisão 4:** (a) PF no Backstage, terceiros nos Processos de Suporte (Casa da Moeda, gov.br, PagTesouro e bancos, Justiça Eleitoral, Serviço Militar). As telas do gov.br e do pagamento ficam no Frontstage.

## Rodada 5: os pontos de falha críticos

❓ **Q5 - Quais pontos de falha são os críticos do blueprint?** Todos os que se aplicam ao caso aparecem no desenho, mas só alguns devem ganhar destaque, senão nada chama atenção. Estes são os candidatos para um adulto no primeiro passaporte:

| Ponto de falha | Etapa | O que a pesquisa sustenta |
|---|---|---|
| **Falta de verba para a produção** | E6 | Aconteceu em 2017 e 2022; em 2025, há versões contraditórias |
| **Sistema da PF fora do ar** | E2 a E7 | Aconteceu em abril de 2024 e janeiro de 2026 |
| **Sem vaga, ou vaga distante** | E4 | A PF declara espera de até 30 dias; a taxa já está paga |
| Não conseguir entrar no gov.br | E2 | Risco possível: mudança de 14/12/2026, sem caso registrado |
| Site intermediário que cobra por serviço gratuito | E2 e E3 | Noticiado em 2024 |
| Documento recusado no posto | E5 | Previsto em norma, sem números |
| Pendência eleitoral, militar ou de CPF | E1 a E5 | Previsto em norma, sem números |
| Não retirar em 90 dias e perder a taxa | E7 | Regra oficial, sem números |

➡️ Recomendo os **três primeiros**: são os que têm evidência mais forte e travam o cidadão mesmo quando ele fez tudo certo. Os demais aparecem no blueprint como pontos de falha comuns.

Você mantém esses três ou troca algum? Aqui a sua experiência pesa: se você ou alguém próximo travou em outro ponto, diga qual e o que aconteceu.

**Resposta da aluna:** Verba, sistema e vaga

**Decisão 5:** críticos: falta de verba para a produção (E6), sistema da PF fora do ar (E2 a E7) e falta de vaga ou vaga distante (E4). Os outros cinco entram como pontos de falha comuns.

## Rodada 6: o que ninguém publicou

❓ **Q6 - Como mostrar no blueprint o que ninguém publicou?** A pesquisa achou a regra, mas não quem executa, em quatro pontos do bastidor:

| Etapa | O que não foi encontrado |
|---|---|
| E5 | Quem, na PF, analisa um alerta de segurança e decide sobre o pedido |
| E5 para E6 | Quem libera o pedido e como os dados chegam à Casa da Moeda |
| E6 para E7 | Como o posto recebe e confere as cadernetas |
| E7 | O que acontece com o passaporte que ninguém retirou |

- **(a) Marcar como lacuna:** o passo aparece na tabela e no diagrama com a marca "responsável não identificado", a verificar com a PF.
- **(b) Deixar fora:** o blueprint mostra só o que tem fonte, e as lacunas vão para uma nota no fim.

➡️ Recomendo a **(a)**. Um blueprint AS-IS serve para tornar visível o que está escondido, e uma passagem sem responsável conhecido é um achado. Preencher com um nome provável seria inventar; tirar do desenho faria o processo parecer mais completo do que a pesquisa comprova.

Qual você escolhe, e por quê?

**Resposta da aluna:** Marcar como lacuna

**Decisão 6:** (a) os quatro passos aparecem na tabela e no diagrama como lacuna, com "responsável não identificado", a verificar com a PF.

## Rodada 7: o formulário da etapa E2

❓ **Q7 - Qual formulário o blueprint mostra na etapa 2?** Um blueprint AS-IS retrata o serviço como ele é hoje, e o "hoje" mudou há quatro dias. Desde 14/12/2026, a PF tem um formulário novo, que exige login gov.br e já traz CPF e data de nascimento da conta. Mas a página de instruções da PF ainda mostra o botão "Não possui gov.br", que leva ao formulário antigo, e ele carregava normalmente em 18/12. A PF não explica quem pode usar o antigo, nem até quando.

- **(a) O novo, com gov.br:** é o caminho oficial atual e vai na coluna principal. O antigo aparece como nota de desvio para quem não tem conta.
- **(b) Os dois, lado a lado:** mostra a convivência das duas rotas, mas divide a etapa E2 e pode passar a ideia de que são equivalentes.

➡️ Recomendo a **(a)**. Mantém uma jornada única e fácil de ler, e a nota registra que a rota antiga ainda existe, com regra de uso não publicada.

Qual você escolhe, e por quê?

**Resposta da aluna:** O novo, com gov.br

**Decisão 7:** (a) a coluna E2 mostra o formulário novo, com login gov.br; o formulário antigo fica como nota de desvio.

## Rodada 8: confirmação do conjunto

❓ **Q8 - Esse conjunto representa o blueprint que você quer?** Juntando suas decisões, ele fica assim:

| Etapa | Cidadão | Parte visível | Bastidor (PF) | Suporte (terceiros) | Pontos de falha |
|---|---|---|---|---|---|
| **E0 Percebe a necessidade** | Decide viajar | — | — | — | — |
| **E1 Prepara documentos** | Reúne documentos e regulariza pendências | Sites da PF e do gov.br | PF publica os requisitos | Justiça Eleitoral, Serviço Militar, Receita Federal (CPF) | Pendência eleitoral, militar ou de CPF |
| **E2 Preenche o formulário** | Entra no gov.br e preenche | Tela de login e formulário | SINPA registra e gera o protocolo | Login gov.br | Não conseguir entrar; site intermediário; **⚠ sistema fora do ar** |
| **E3 Paga a taxa** | Paga R$ 257,25 | Tela de pagamento | SINPA vincula o pagamento ao protocolo | PagTesouro e bancos | Site intermediário; **⚠ sistema** |
| **E4 Agenda** | Escolhe posto e horário | Agenda na internet | Gestor do posto publica as vagas | — | **⚠ sem vaga ou vaga distante**; **⚠ sistema** |
| **E5 Comparece ao posto** | Leva originais, faz foto e digitais | Atendente confere e coleta | Consultas a SINPA, STI-MAR, AFIS e bases; **lacuna:** quem analisa alerta | Justiça Eleitoral, Serviço Militar | Documento recusado; pendência; **⚠ sistema** |
| **E6 Aguarda a produção** | Consulta o andamento | Consulta e e-mail de aviso | **Lacunas:** quem libera o pedido e como o posto recebe a caderneta | Casa da Moeda | **⚠ falta de verba**; **⚠ sistema** |
| **E7 Retira** | Confere e recebe | Atendente de entrega | SINPA registra a entrega e cancela após 90 dias; **lacuna:** destino do não retirado | — | Não retirar em 90 dias; **⚠ sistema** |

O diagrama mostraria esse mesmo caminho com setas, os desvios (sem vaga, documento recusado, alerta, não retirada) e as lacunas em destaque.

➡️ Recomendo **confirmar**. Se algo não corresponde ao que você decidiu ou já viu na prática, diga agora: ainda é fácil mudar.

Com o seu "sim", monto o blueprint, o diagrama e o README aqui na pasta. Antes de criar o repositório público, pergunto de novo.

**Resposta da aluna:** Sim, pode montar

**Decisão 8:** conjunto confirmado. Fim da sessão.
