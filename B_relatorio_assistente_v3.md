# Service Blueprint AS-IS: passaporte comum pela Polícia Federal (v3, final)

**Autor:** Claude Sonnet 5.5 · **Data:** 18/12/2026 · **Responde a:** `B_relatorio_auditoria_v2.md` (M365 Copilot, GPT-5), pontos G1 a G22.

**Marcação:** FATO / INFERÊNCIA / HIPÓTESE; confiança A/M/B; **[L]** página lida (às vezes por extração automática); **[S]** só resumo de busca; **[NÃO VERIFICADO]**; **[VERIFICAR EM CAMPO]**. Base: **N** norma; **D** declarado em página oficial; **I** inferido. **Nada foi observado em campo**: isto é a operação prescrita e declarada. Recorte: adulto, no Brasil, prazo normal. "IN" = IN DG/PF 173/2020. Fontes S na seção 10. **P** = fail point; **K** = decisão ou controle.

## 0. Resposta à auditoria 2

(a) corrigido; (b) defendido; (c) pendente. Total: **13 (a), 2 (b), 7 (c)**.

| Ponto | Trat. | O que mudou da v2 para a v3 | Seção |
|---|---|---|---|
| G1 alertas | c | K2 separa alerta, confirmação e decisão; responsáveis seguem desconhecidos | 4, 7, 9 |
| G2 não retirados | c | Custódia e destino entram no pedido via LAI | 4 (K13), 9 |
| G3 satisfação | c | A pesquisa é instrumento, não evidência de qualidade | 3 |
| G4 contrato | c | Página oficial mostra vigência até 21/09/2026; prorrogação só em imprensa | 3.1 |
| G5 Casa da Moeda | c | Passagem desenhada como interface contratual de execução não verificada | 3, 6, 7 |
| G6 simplificado | a | Todas as condições do art. 46 na regra | 2.3 |
| G7 Gov.br | a | Novo formulário, autenticação e importação de dados; rota antiga ainda linkada | 2, 3, 6, 7 |
| G8 falha de login | a | Novo P19, risco potencial | 5 |
| G9 encaixe | a | Decisão K14 entre a prova e o atendimento | 4, 7 |
| G10 bases | a | Diagrama separa documentos, bases, biometria e alerta | 7 |
| G11 etapas | a | Conclusão, registros, envio, produção, recebimento e status no diagrama | 7 |
| G12 prazo | c | Três estados; fundamento de alteração não localizado | 2.5 |
| G13 entrega agendada | a | Divergência entre duas páginas registrada | 2 (E7), 2.5 |
| G14 90 dias | a | Contagem retomada em 03/11/2021 (S28); aviso de suspensão é desatualizado | 2.5 |
| G15 tempo | **b** | Mantido: a página declara espera **e** duração em separado | 2 (E5) |
| G16 N/D/I | a | Base marcada afirmação por afirmação | 2, 3 |
| G17 matriz | a | Matriz consolidada incluída | 6 |
| G18 execução real | c | Limitação mantida no topo e na cobertura | topo, 11 |
| G19 suspensões | a | Episódios separados em confirmado, noticiado e contestado | 5.1 |
| G20 abril/2024 | **b** | A causa não é hipótese de jornal: a Agência Brasil a atribui à PF. Redação ajustada | 5.1 |
| G21 legado | a | Orientações anteriores a 14/12 marcadas | 2.4 |
| G22 atraso | a | Novo P20 e K15 | 4, 5 |

**Defesas.** *G15:* a S1 traz, na mesma etapa, "tempo estimado de espera: até 20 minutos" e duração "entre 5 e 20 minutos"; os 5 a 20 min são declarados, não inferidos. *G20:* a S30 (agência pública) diz que a PF informou ter suspendido o agendamento após detectar **tentativa** de invasão. A auditoria não deu o link do comunicado que examinou, e não localizei o original. Confiança M.

**Fora da lista G:** F37 (aceita com ressalva) mantém-se: repetição sem estimativa de frequência. Os "Parciais" F2, F3, F7, F23, F33, F39 e F40 e os pendentes F9, F16 e F34 estão nos G correspondentes. As três questões do parecer final correspondem a G7/G21, G9 a G11 e G5.

**Mudanças sem gatilho da auditoria:** 90 dias "corridos" (S1); totais da taxa de R$ 334,42 e R$ 514,50; divergência sobre o tempo do Pix; campos de fail point pedidos no meta-prompt (linha, causa, data, evidência); resumo executivo.

## 1. Resumo executivo

O cidadão reúne documentos, preenche o formulário (desde 14/12/2026 integrado ao Gov.br), paga, agenda, vai ao posto, aguarda e retira. A PF atende e controla; a Casa da Moeda produz e transporta.

**Cinco falhas mais críticas** (julgamento meu, I, M; não há dado de frequência): P1 suspensão por orçamento; P2 queda de sistema; P19 autenticação Gov.br; P3 vaga distante; P9 perda por não retirada.

**Maiores lacunas:** tratamento de alertas; troca de dados com a Casa da Moeda; execução real nos postos; volumes e tempos; prorrogação do contrato.

## 2. Jornada na ótica do cidadão

| Etapa | Ação | Precisa ter; custo; tempo | Desvios |
|---|---|---|---|
| **E0 Descobrir** | "Vou precisar de passaporte" | Viagem, estudo, trabalho. No Mercosul a identidade recente pode bastar (D, S4) | Desiste se não precisar (I) |
| **E1 Preparar** | "O que levo?" | Identidade, CPF, passaporte anterior ou ocorrência, certidões de nome. Prova eleitoral ou militar só se a base divergir (N, art. 43). CPF suspenso, cancelado ou nulo impede (D, S8) | Regulariza fora da PF; obtém autorização de menor (N) |
| **E2 Pedir** | "Entro no Gov.br e preencho" | Conta Gov.br Bronze ou superior (D, S1), individual, inclusive menor (D, S24, S25); CPF e nascimento vêm da conta (D, S25); até 10 min (D, S1) | Sem conta: a S25 ainda tem o botão "Não possui gov.br" para o formulário antigo (ver 2.4). Informação falsa é crime (D, S1) |
| **E3 Pagar** | "Pago a taxa" | R$ 257,25; Pix, cartão (+R$ 7,69 à vista), boleto ou DDA (D, S4). Compensação: 24 a 72 h; Pix "imediata" (S1) ou minutos a 24 h úteis (S4). Taxa vale 5 anos (D, S4) | Sem compensação não agenda; protocolo sem uso há mais de 6 meses pode ser cancelado (D, S4) |
| **E4 Agendar** | "Escolho posto e horário" | "1 a 15 dias úteis" (D, S1) ou "1 a 30 dias" (D, S3) | Um por CPF; 2 reagendamentos a cada 30 dias (D, S5). Sem vaga: outro horário ou posto; encaixe ou urgência sob decisão (K14) |
| **E5 Comparecer** | "Levo originais; foto e digitais" | Obrigatório (N). Espera até 20 min; atendimento 5 a 20 min (D, S1) [VERIFICAR EM CAMPO] | Simplificado (2.3). Documento recusado: retorna a E1 (I, M). Atraso conta como desistência (D, S27) |
| **E6 Aguardar** | "Já ficou pronto?" | Consulta pelo protocolo; e-mail de aviso (D, S10, S26). Prazo: 2.5 | Sem e-mail após o prazo: ir ao posto (D, S26). Urgência posterior exige novo pedido e taxas (D, S4) |
| **E7 Retirar** | "Busco e confiro" | Identidade original; espera até 30 min, entrega 2 a 5 min (D, S1); só o titular, sem procuração (D, S26) | Ordem de chegada ou senha (S26) **ou** agendamento, conforme o posto (S1). Não retirado em 90 dias corridos do atendimento: cancelado, taxa perdida (N o prazo; D o marco, S26) |

**Variações:** menor de 12 não coleta digitais; menor de 5 leva foto 5x7 (N, art. 47). Prioridade: deficiência, autismo, 60+, gestante, lactante, criança de colo, obesidade, mobilidade reduzida, doador de sangue (D, S4). Impedimento grave com viagem iminente: atendimento ou entrega fora do posto, autorizados pela chefia (N, arts. 40 e 57). Sem internet: o pedido é eletrônico (N, art. 39); canal assistido oficial não localizado. Perda ou extravio: ocorrência e taxa (P18). Validade: adulto 10 anos; menor, 1 a 5 (N, art. 61).

### 2.1 Menores

- Menor de 18 não emancipado precisa de autorização dos genitores ou responsável (N, arts. 20 e 33); autorizações e procurações valem se lavradas há menos de 1 ano (art. 30).
- Genitores presentes assinam (art. 21). Um ausente: óbito, firma reconhecida, procuração, ato consular ou notarial, ou perda do poder familiar (art. 21). Nenhum presente: procurador maior (arts. 22 e 24). Divergência entre os pais: juiz (Decreto, art. 27; IN, art. 35).
- 16 e 17 anos: presença dos pais dispensável com formulário de firmas reconhecidas ou procuração (art. 23); desacompanhado, só com o formulário (art. 24). Menor de 16: acompanhado (D, S4).
- Entrega: menor de 12 não precisa ir, o responsável assina recibo; 12 a 15, acompanhado; 16 ou mais, sozinho (N, arts. 51, 54 e 55).
- Divergências: o Decreto (art. 21, §1º, I) exige responsável até 17; a S4 manda todo solicitante comparecer.

### 2.2 Urgência e emergência

| | Urgência (passaporte comum) | Emergência |
|---|---|---|
| Quando | Não pode esperar o prazo regular | Saúde, patrimônio, trabalho imprevisto, catástrofe etc. (art. 80, §1º) |
| Decide | Gestor local, com documentos (art. 60) | Gestor local, justificando (art. 80, §2º) |
| Produção | Expressa (art. 60) | No posto (art. 81) |
| Prazo | "Até 72 h úteis" (S4) ou "1 ou 2 dias úteis" (S3) | Até 24 h da confirmação dos dados (art. 83) |
| Validade | Como o comum | Até 1 ano; nem todo país aceita |
| Turismo | S3: não é imprevisto | Admitido se a urgência não atender (art. 80, §3º) |

Ambos custam mais R$ 77,17 (total R$ 334,42), pagos no atendimento, em unidade habilitada. Provar não garante concessão (I, M).

### 2.3 Atendimento simplificado (art. 46, N, A)

É **obrigatório** quando, cumulativamente: requerente maior de 18; biometria com digitais de passaporte anterior no SINPA; dados pessoais impressos no último passaporte sem alteração; e sem erro material neles, visível ou apontado pelo titular. Dispensa apresentar documentos e reconferir a biografia. Só deixa de valer se a biometria falhar ou der inconsistente, ou se for comprovada alteração de dado impresso (art. 46, §1º; art. 49). O órgão central pode estendê-lo a registros migrados e a jovens de 16 e 17 anos (§2º). Aplicação nos postos [VERIFICAR EM CAMPO].

### 2.4 Mudança de 14/12/2026: o que vale

**Confirmado (S24, D, A):** novo formulário integrado ao Gov.br, com autenticação prévia, preenchimento parcial pelos dados da conta e cadastro próprio para crianças e adolescentes. A S1, modificada no mesmo dia, pede conta Bronze ou superior.

**Em aberto:** a S25 (atualizada em 13/12) mantém o botão para o formulário antigo, que carregava em 18/12 (S29). Nem a nota nem a S25 explicam quem pode usá-lo ou até quando. Como pai ou mãe acompanha o cadastro do menor também não está dito. [VERIFICAR EM CAMPO]

**Orientações anteriores a 14/12**, sem confirmação para o novo formulário [NÃO VERIFICADO]: S3, S5, S10, S19, S26 e S4 (atualizada em 01/10/2026), inclusive e-mail com protocolo e a regra de CPF errado (P13). Etapas presenciais: a nota não informa mudança.

### 2.5 Prazos e divergências

| Estado | Conteúdo |
|---|---|
| 1. Norma comprovada | Entrega em até 6 dias úteis do atendimento (art. 52) |
| 2. Estimativa operacional comprovada | "6 dias úteis" (S4); "a partir de 6" (S3); "em geral 6 a 10", conforme a logística (S1, S26), podendo aumentar antes de férias e feriados (S1) |
| 3. Fundamento para exceder 6 | **Não localizado.** O art. 52, parágrafo único, permite ao órgão central mudar o máximo por ato, com localidades e período |

Sem o ato, não se pode dizer que 7 a 10 dias úteis estejam autorizados nem que violem a norma. Tempo real sem dado [VERIFICAR EM CAMPO].

**Entrega:** a S26 (13/05/2026) diz que não há agendamento; a S1 (14/12/2026), que o posto informa se será por ordem de chegada ou agendada. A S1 é mais recente, mas vale o procedimento do posto [VERIFICAR EM CAMPO].

**90 dias:** a contagem, suspensa na pandemia, foi retomada em 03/11/2021 (Portaria 26-DIREX/PF, S28). A frase da S4 de que o cancelamento está suspenso é **desatualizada** (FATO, A).

## 3. Bastidores e responsáveis

| Etapa | Linha de frente | Bastidor (ator, verbo, objeto) | Apoio e passagem | Confiança |
|---|---|---|---|---|
| E1 | Sites gov.br e PF | PF publica requisitos (D) | Cartório, Justiça Eleitoral, órgão militar, Receita (I) | M |
| E2 | Login e formulário | Gov.br autentica e fornece dados (D); SINPA registra pedido e gera protocolo (D) | Gov.br → formulário PF: CPF, nascimento | A; mecanismo não verificado |
| E3 | PagTesouro, banco | SINPA detecta pagamento e vincula guia ao protocolo (N, art. 17) | Arrecadação → PF | A |
| E4 | Agenda web | Posto publica agenda; gestor local reserva até 5% e comunica anormalidades à DPAS (N, art. 96) | SINPA | A para a regra |
| E5 | Atendente habilitado (N, art. 101) | Confere biografia e biometria (N, arts. 41, 47 a 49); vê eleitoral e militar (art. 12); cancela o anterior (art. 50); anexa; informa data (art. 51) | SINPA, STI-MAR, AFIS (N, art. 100); TSE, Serviço Militar | A |
| E6 | Consulta, e-mail | Casa da Moeda confecciona, personaliza e distribui (D, S3, S11); PF acompanha contrato (I) | **Interface contratual:** integração de sistemas prevista (D); execução [NÃO VERIFICADO] | M |
| E7 | Atendente de entrega | Confere biometria e entrega (N, art. 52); registra exceções; SINPA cancela em 90 dias (N, art. 51) | SINPA | A |

**Segurança (art. 100, N):** STI-MAR (alertas de tráfego internacional), AFIS (digitais) e SINPA são consultados para todo requerente; entrega sem a checagem só em caso excepcional justificado pelo supervisor. Quem é procurado ou impedido pela Justiça não recebe passaporte (art. 3º, VIII).

**Sem responsável identificado:** análise de alerta; confirmação do impedimento; liberação para produção; infraestrutura do SINPA; recebimento das cadernetas no posto.

**Pesquisa de satisfação (S15):** existe o instrumento; não há resultados públicos localizados. Nada prova sobre qualidade ou frequência de problemas.

### 3.1 Produção, contrato e dinheiro

| Afirmação | Base; confiança |
|---|---|
| Contrato 40/2022, por inexigibilidade: emissão, personalização, confecção, distribuição, entrega, integração com sistemas da PF, cadernetas de emergência e solução para personalizá-las (3º aditivo, S11) | D; A para o objeto naquele aditivo |
| 3º aditivo: até 2,515 milhões de unidades, R$ 280,4 milhões, 22/09/2024 a 21/09/2025 | D; A |
| Apostilamento de reajuste: R$ 307,9 milhões desde 22/09/2025; vigência 21/09/2022 a **21/09/2026** (S31) | D; A |
| Aditivo 7/2026 prorrogaria até 21/09/2027 (S12, imprensa citando o DOU; o extrato não abriu) | Vigência atual **indeterminada** em fonte oficial; B |
| Prazos e níveis de serviço; controles de transmissão e recebimento | [NÃO VERIFICADO] |
| Taxa é receita do Funapol (LC 89, art. 3º) | N; A. Não demonstra como a caderneta é paga |

## 4. Decisões e exceções

| ID | Decisão; quem | Resultado que muda o fluxo | Base |
|---|---|---|---|
| K1 | Documentos aceitos? Atendente | Segue, pede outro ou volta (arts. 11, 38, 42) | N |
| K2 | **Alerta** automático (sistemas) → **confirmação** de impedimento (quem: [NÃO VERIFICADO]) → **decisão** (quem: [NÃO VERIFICADO]) | Alerta não equivale a impedimento. Confirmado, barra (arts. 3º e 100). Condenado: PF recomenda autorização do juiz (S4) | N, D, I |
| K3 | Base eleitoral ou militar respondeu? SINPA | Divergência: documentos (arts. 13, 16, 43, 44). Indisponível: declaração ou documento (art. 45) | N |
| K4 | Simplificado? SINPA e atendente | 2.3 | N |
| K5 | Urgência ou emergência? Gestor local | Concede ou nega (arts. 60 e 80) | N |
| K6 | Erro de inclusão após confirmar? Atendente | Corrige; se atinge a identificação, erro de ofício e cancelamento (art. 89) | N |
| K7 | Outro documento ou validade menor? Posto | Justificativa obrigatória (arts. 38 e 61) | N |
| K8 | Primeiro passaporte de menor de 12, pais estrangeiros não residentes? Posto | Diligências; indício de crime leva a inquérito (art. 58) | N |
| K9 | Erro de ofício? Posto | Novo documento urgente sem custo (art. 92); erro que veio do documento apresentado paga taxa (S4) | N, D |
| K10 | Erro de fabricação? Posto | Novo sem custo (art. 93); necessidade imediata: emergência (art. 94), trocada em até 90 dias | N |
| K11 | Biometria na entrega possível? Atendente | Se não: recibo arquivado 5 anos (art. 53) | N |
| K12 | Dados corretos? Titular | Erro: nova caderneta, cerca de 3 dias úteis (S4) | D |
| K13 | Destino do cancelado? Posto e delegacia | Art. 98: incineração, com ressalvas. Se alcança o não retirado e sua custódia: **pendente** | N, I |
| K14 | Sem vaga a tempo: a prova justifica encaixe ou urgência? Posto | Encaixe só sem prejuízo aos agendados (S4); pode ser negado | D |
| K15 | Atrasado: há como atender hoje? Posto | Só sem atrasar os próximos ou o fechamento; senão, remarca (S27; remarcação I) | D, I |

**Registros e evidências adicionais:** passaporte anterior devolvido com "CANCELADO" (art. 50); autorizações escaneadas e guardadas 5 anos (art. 26); recibos e carimbo de quem não assina (arts. 54 e 56); relatório do art. 58. Sem call center da PF (D, S1). Senha, sinalização e acessibilidade reais: [VERIFICAR EM CAMPO].

## 5. Fail points e esperas

Linha onde nasce: AC ação do cidadão; FS frontstage; BS backstage; PS suporte. Evidência: ofi = oficial; imp = imprensa; nor = só regra (falha potencial, sem ocorrência comprovada).

| ID | Etapa/linha | Falha → efeito; causa | Frequência, data; evidência |
|---|---|---|---|
| P1 | E6/PS | Produção suspensa → sem previsão; orçamento | Recorrente, ver 5.1; ofi, imp |
| P2 | E2-E7/PS | Sistema fora → não pede, agenda ou retira; causas variadas. Há formulário de erro (S19); urgente vai ao posto (S4) | 04/2024, 01/2026; ofi, imp |
| P3 | E4/BS | Vaga distante; capacidade (I) | Até 30 dias (S3); ofi |
| P4 | E2-E3/AC | Assessoria cobra por serviço gratuito e coleta dados | Até R$ 149, 2024 (S20); imp |
| P5 | E6/FS | Informação divergente ou velha (2.5) → expectativa errada (I) | Atual; ofi |
| P6 | E6/BS | Atraso de confecção | Isolado, 2016, julgado 2026 (S21); imp |
| P7 | E1-E5/PS | Pendência eleitoral, militar, CPF ou judicial → barra | Sem dado; nor |
| P8 | E5/AC | Documento recusado ou autorização incompleta → retorno | Sem dado; nor, I |
| P9 | E7/AC | Não retira em 90 dias → cancelado, taxa perdida | Sem dado; ofi (regra) |
| P10 | E1-E6/FS | Sem telefone → dúvida sem canal imediato (ser falha: I) | Permanente; ofi |
| P11 | E5/BS | Biometria inconsistente → atendimento completo | Sem dado; nor |
| P12 | E3-E4/AC | Valor, meio ou protocolo errado → não agenda | Sem dado; ofi (S4, S5) |
| P13 | E2/AC | CPF errado inutiliza protocolo. No novo formulário o CPF vem da conta: talvez só na rota antiga (I, B) | Sem dado; ofi anterior a 14/12 |
| P14 | E6-E7/BS | Dado errado ou defeito na caderneta → nova emissão | Sem dado; nor |
| P15 | E3/AC | Pagamento a destinatário falso. Correto: CNPJ iniciado em 00.394.494 | Sem dado; ofi (S4) |
| P16 | E4/FS | Nenhum horário, taxa já paga | Sem dado; ofi (S5) |
| P17 | E7/FS | Biometria impossível na entrega → recibo | Sem dado; nor |
| P18 | E5/AC | Sem o passaporte válido anterior: taxa dobra (R$ 514,50), salvo furto, roubo, apreensão ou calamidade (art. 19) | Regra; ofi |
| P19 | E2/PS | **Potencial:** não autentica no Gov.br, menor sem conta ou dados não importados → não preenche, salvo rota antiga | Nenhuma ocorrência localizada; I a partir de S24 |
| P20 | E5/AC | Chega após o horário → desistência, salvo K15 | Sem dado; ofi (S27) |

**Esperas:** W1 compensação; W2 vaga; W3 produção e transporte.

### 5.1 Episódios de sistema e orçamento

| Grau | Episódio |
|---|---|
| Confirmado pela PF | Nota citada: confecção suspensa a partir de 19/11/2022, sem previsão (S23) |
| Confirmado, causa via imprensa | 18/04/2024: agendamento indisponível; a PF informou tentativa de invasão da rede (S30); retorno em 24/04 [S] (S17) |
| Noticiado | 2017: confecção parada de 27/06 até retomada anunciada em 24/07 (S22); 20 e 21/01/2026: instabilidade (S18) |
| Contestado | 06/11/2025: S13 diz que a PF confirmou a suspensão; S14, que R$ 60 milhões a evitaram até o fim do mês. Desfecho não apurado |

A série é incompleta e não serve de indicador.

## 6. Matriz consolidada do blueprint

| Camada | E0 | E1 | E2 | E3 | E4 | E5 | E6 | E7 |
|---|---|---|---|---|---|---|---|---|
| **Evidências físicas** | Viagem, exigência | Lista, certidões | Login, formulário, protocolo | Cobrança, comprovante | Confirmação [campo] | Guichê, câmera, leitor, recibo com prazo, anterior cancelado | Status, e-mail | Caderneta, recibo |
| **Ações do cidadão** | Percebe a necessidade | Reúne documentos | Autentica, preenche | Paga | Agenda | Comparece, apresenta, coleta | Consulta, aguarda | Retira, confere |
| ***Linha de interação*** | — | — | — | — | — | — | — | — |
| **Frontstage** | Nenhum | Sites | Gov.br, formulário | PagTesouro, banco | Agenda web | Atendente | Consulta, e-mail | Atendente |
| ***Linha de visibilidade*** | — | — | — | — | — | — | — | — |
| **Backstage** | Nenhum | PF publica | SINPA registra | SINPA vincula guia | Posto gere agenda | Confere, cancela anterior, anexa; K2 a K8 | Libera [?], produz, transporta, recebe [?] | Baixa, registra, cancela |
| ***Linha de interação interna*** | — | — | — | — | — | — | — | — |
| **Processos de suporte** | Nenhum | Cartório, TSE, militar, Receita | Gov.br, SINPA | Arrecadação, Funapol | SINPA, DPAS | STI-MAR, AFIS, SINPA | Casa da Moeda, contrato 40/2022, logística | SINPA |
| **Normas** | — | IN 3-19 | IN 39; Lei 14.129 (I) | IN 17; LC 89 | IN 96 | IN 39-51, 100, 101 | IN 52, 60 | IN 52-58 |
| **Fail points** | Nenhum identificado | P7, P10 | P2, P4, P13, P19 | P4, P12, P15 | P2, P3, P16 | P2, P7, P8, P11, P18, P20 | P1, P2, P5, P6, P14 | P2, P9, P14, P17 |

## 7. Fluxo

```mermaid
flowchart TD
 E1["E1 Preparar"] --> A{"E2 Gov.br autentica? P19"}
 A -- "não" --> L["Rota antiga, se aplicável [campo]"] --> F2
 A -- sim --> F2["Formulário e protocolo"] --> E3["E3 Pagar"] --> W1(["W1"]) --> V{"E4 Vaga a tempo?"}
 V -- sim --> W2(["W2"]) --> H{"No horário? P20"}
 V -- "não" --> PR["Apresenta prova"] --> K14{"K14 Posto autoriza?"}
 K14 -- "não" --> W2
 K14 -- sim --> E5
 H -- sim --> E5["E5 Atendimento"]
 H -- "não" --> K15{"K15 Cabe hoje?"}
 K15 -- sim --> E5
 K15 -- "não" --> V
 E5 --> S{"K4 Simplificado e biometria confere?"}
 S -- sim --> B
 S -- "não" --> D{"K1 Documentos aceitos?"}
 D -- "não" --> E1
 D -- sim --> B{"K3 Bases responderam?"}
 B -- "não" --> C45["Art. 45: declaração ou documento"] --> AL
 B -- sim --> AL{"K2 Alerta?"}
 AL -- sim --> CF{"Impedimento confirmado? responsável ?"}
 CF -- sim --> X1["Barrado; trâmite não publicado"]
 CF -- "não" --> REG
 AL -- "não" --> REG["Conclui: registra, cancela anterior, anexa, informa prazo"]
 REG --> U{"K5 Urgência ou emergência?"}
 U -- "emergência" --> PE["Produz no posto"] --> ST
 U -- "urgência" --> EXP["Envio expresso [?]"] --> CM
 U -- "não" --> ENV["Liberação e envio de dados [?]"] --> CM["Casa da Moeda produz (W3)"]
 CM --> RC["Transporte e recebimento no posto [?]"] --> ST["Status e e-mail"]
 ST --> R{"E7 Retirou em 90 dias do atendimento?"}
 R -- "não" --> X2["Cancelado; destino físico ?"]
 R -- sim --> OK{"K12 Correta?"}
 OK -- "não" --> NE["Registra erro, nova emissão"] --> CM
 OK -- sim --> FIM["Passaporte em mãos"]
```

`[?]` = passo inferido ou interface sem procedimento publicado.

## 8. Normativos

| Norma e dispositivo | Obriga | Etapas | Situação |
|---|---|---|---|
| Decreto 5.978/2006, anexo (redação do 8.374/2014), arts. 5º, 20, 21, 27, 29, 30, 38 | Expedição, requerimento e entrega pessoais, menor, cancelamento, taxa | Todas | [L] S6 |
| IN, arts. 3º a 35-A | Condições, documentos, bases, menores | E1, E5 | [L] S7, com alterações de 2023 e 2024 |
| IN, arts. 39 a 61 | Pedido, atendimento, entrega, urgência, validade | E2 a E7 | Idem |
| IN, arts. 80 a 83; 87 a 101 | Emergência, erros, agenda, destruição, segurança, habilitação | E4 a E7 | Idem |
| LC 89/1997, art. 3º (redação da Lei 15.480/2026) | Destino da taxa | E3 | [L] S9 |
| Portaria 26-DIREX/PF/2021 | Retomada dos 90 dias | E7 | Citada em S28; texto não aberto |
| Portaria MJ 927/2015; Leis 14.534/2023 (CPF) e 10.048/2000 (prioridade) | Taxas, CPF, prioridade | E1 a E5 | Citadas pela PF; texto não aberto |
| Leis 13.460/2017, 13.709/2018, 13.146/2015, 14.129/2021 | Usuário, dados, acessibilidade, governo digital | E2 a E7 | Aplicação é interpretação minha; dispositivos [NÃO VERIFICADO] |

## 9. Lacunas e verificação em campo

**Lacunas:** G1 a G5, G12 e G18; rota antiga e acesso de menores no Gov.br; execução do art. 46; volumes, tempos, frequências e resultados de pesquisa; desfecho de 2025; auditoria do TCU ou CGU sobre o serviço (não localizada); canal para quem não tem internet.

**Observar no site:** login, conta de menor, dados importados, rota antiga, erros, vagas em três postos, status, e-mails.

**Observar no posto:** senha, filas, tempos, simplificado, recusas, atrasos, encaixe, forma de entrega, conferência, acessibilidade.

**Pedir via LAI:** fluxo e responsáveis após alerta; cadeia de custódia e destino dos não retirados; troca de dados e recebimento com a Casa da Moeda; contrato vigente, último aditivo e níveis de serviço; atos do art. 52; volumes, recusas, erros, cancelamentos e indisponibilidades (2022 a 2026); resultados da pesquisa.

**Perguntar a usuários:** conseguiu entrar no Gov.br, inclusive para os filhos? Usou site não oficial? Quanto esperou? Voltou ao posto? Como soube que ficou pronto?

## 10. Fontes

Acesso em 18/12/2026, salvo indicação. `PF` = https://www.gov.br/pf/pt-br/assuntos/passaporte · `NOT` = https://www.gov.br/pf/pt-br/assuntos/noticias · `CB` = https://www.correiobraziliense.com.br/brasil. (S2 não é usado.)

- S1 [L] https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro
- S3 [L] PF/suporte/duvidas_/inicio/prazo-de-entrega
- S4 [L] PF/duvidas
- S5 [L] PF/documentacao/formulario/pagar-taxa/agendamento/duvidas
- S6 [L] https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/Decreto/D5978.htm
- S7 [L] PF/legislacao/instrucao-normativa-173
- S8 [L, trecho] PF/documentacao/lista-brasileiro
- S9 [L] https://www.planalto.gov.br/ccivil_03/leis/lcp/lcp89.htm
- S10 [L] PF/ajuda/duvidas_/entrega/entrega-prazos-e-acompanhamento
- S11 [L] https://www.gov.br/pf/pt-br/assuntos/licitacoes/2022/diretoria-de-administracao-e-logistica-policial-dlog/contratos/t3-ao-contrato-40-2022-cgad-e-casa-da-moeda-do-brasil
- S12 [L] https://atlaspublico.com.br/noticias/policia-federal-prorroga-contrato-com-casa-da-moeda-para-88317
- S13 [L] https://www.gazetadigital.com.br/editorias/brasil/emissao-de-passaportes-e-suspensa-em-todo-o-brasil-saiba-mais-detalhes/827622
- S14 [L] https://olhardigital.com.br/2025/11/06/pro/emissao-de-passaporte-esta-garantida-apenas-ate-o-fim-do-mes/
- S15 [L] https://servicos.pf.gov.br/sinpa/pesquisaSatisfacao.do?dispatcher=exibirPesquisaSatisfacao&validate=true
- S17 [S] https://istoedinheiro.com.br/pf-retoma-agendamento-online-para-emissao-de-passaporte
- S18 [L, 04/12] CB/2026/01/7337594-apos-dois-dias-fora-do-ar-emissao-de-passaportes-na-pf-e-normalizada.html
- S19 [L] PF/formularios/reportar-erro-1
- S20 [L, 04/12] https://www.opovo.com.br/noticias/brasil/2024/09/22/pf-monitora-sites-que-cobram-taxa-para-intermediar-obtencao-de-passaporte.html
- S21 [L, 04/12] https://conjur.com.br/2026-fev-16/atraso-na-emissao-de-passaporte-gera-indenizacao-por-danos-morais/
- S22 [L] https://www.jornaldealagoas.com.br/nacional/2017/07/24/694-casa-da-moeda-deve-retomar-nesta-segunda-feira-confecco-de-passaportes
- S23 [L] CB/2022/11/5052937-falta-de-verba-suspende-emissao-de-passaportes-a-partir-deste-sabado-19.html
- S24 [L] NOT/2026/12/pf-lanca-novo-formulario-de-solicitacao-de-passaporte-integrado-ao-gov.br
- S25 [L] PF/documentacao/formulario/instrucoes
- S26 [L] PF/documentacao/formulario/pagar-taxa/agendamento/atendimento-presencial/consultar-andamento/entrega-do-passaporte/instrucoes-de-entrega
- S27 [L] PF/ajuda/duvidas_/atendimento/atendimento-horario-escolhido-e-tolerancia
- S28 [L] NOT/2021/11/pf-retoma-prazo-para-cancelamento-automatico-de-passaportes-pelo-sinpa-sistema-nacional-de-passaportes
- S29 [L] https://servicos.pf.gov.br/sinpa/inicializacaoSolicitacao.do?dispatch=inicializarSolicitacaoPassaporte
- S30 [L] https://agenciabrasil.ebc.com.br/geral/noticia/2024-04/agendamento-online-para-passaportes-esta-indisponivel-temporariamente
- S31 [L] https://www.gov.br/pf/pt-br/assuntos/licitacoes/2022/diretoria-de-administracao-e-logistica-policial-dlog/contratos/3o-apostilamento-reajuste-contrato-40-2022-cgad-e-casa-da-moeda-do-brasil

## 11. Cobertura

- **Sustentado por norma ou página oficial:** jornada, atendimento, menores, urgência, emergência, exceções, entrega.
- **Parcial:** novo acesso Gov.br, produção, contrato, alertas, cancelados.
- **Sem cobertura:** execução real, postos e variações, tempos, volumes e frequências. Regra ou declaração não provam que o procedimento é cumprido.
- O diagrama e a matriz são a síntese da pesquisa; o blueprint final sai da entrevista com a aluna. Só AS-IS.
