# Service Blueprint AS-IS: emissão do passaporte comum pela Polícia Federal (relatório v1)

> **Prompt executado:** `A_meta_prompt.md` (bloco "Prompt").
> **Executado por:** Claude (Claude Code), em 04/12/2026, com busca web e leitura de páginas no navegador. Não é a ferramenta Deep Research e ainda não passou por auditoria.
> **Perguntas prévias:** nenhuma; o recorte do prompt foi suficiente.
> **Legenda:** FATO | INFERÊNCIA | HIPÓTESE; confiança A (alta), M (média) ou B (baixa). **[L]** = página aberta e lida. **[S]** = visto só no resumo de um buscador. **[NÃO VERIFICADO]** = sem fonte.

## 1. Resumo executivo

**Jornada em sete etapas:**

- **E1:** o cidadão reúne documentos e resolve pendências.
- **E2:** preenche o formulário na internet.
- **E3:** paga a taxa.
- **E4:** agenda o atendimento.
- **E5:** comparece ao posto, com conferência de documentos e biometria.
- **E6:** aguarda a produção e acompanha o andamento.
- **E7:** retira o passaporte no mesmo posto.

**Cinco fail points mais críticos:**

1. **F1:** a produção já foi interrompida por falta de orçamento (2017, 2022 e 2025, segundo a imprensa).
2. **F2:** o sistema ficou instável em 20 e 21/01/2026 e afetou atendimento e retirada.
3. **F3:** a espera por vaga pode chegar a 30 dias, segundo a própria PF.
4. **F4:** sites intermediários cobram taxa extra de quem acha estar no canal oficial.
5. **F5:** as fontes oficiais divergem sobre o prazo de entrega ("até 6", "a partir de 6" e "entre 6 e 10" dias úteis).

**Maiores lacunas:** o bastidor entre o atendimento e o envio para a Casa da Moeda; a logística até o posto; dados de volume, tempo e frequência de falhas; auditoria do TCU ou da CGU específica sobre o serviço (não localizada); a data de retomada após a suspensão de 2025.

### 1.1 Resultado das pistas iniciais

| # | Pista | Veredito |
|---|---|---|
| 1 | Fluxo formulário → taxa → agendamento → atendimento → produção → retirada | **Confirmada** [L] (S1) |
| 2 | Taxa de R$ 257,25 | **Confirmada** [L]: urgência e emergência somam R$ 77,17 (total R$ 334,42); passaporte válido perdido ou extraviado soma R$ 257,25 (total R$ 514,50). Furto ou roubo comprovado paga só a taxa comum (S1, S2) |
| 3 | Decreto 5.978/2006, alterado pelo 8.374/2014 | **Confirmada** [L]: dá nova redação ao regulamento anexo ao Decreto 1.983/1996 (S4) |
| 4 | IN 173/2020 vigente | **Parcial**: o texto no site da PF traz alterações das IN 261/2023 e 283/2024 [L]; não localizei revogação (S5) |
| 5 | Casa da Moeda produz a caderneta | **Confirmada** [L]: produz e transporta até o posto (S3) |
| 6 | Só o titular retira; 90 dias | **Corrigida** [L]: o prazo está confirmado; o menor de 12 anos não precisa comparecer, e o responsável retira (S1, S5) |
| 7 | Prazo de 6 a 10 dias úteis | **Corrigida**: consta em página oficial, mas diverge de outras duas fontes oficiais (ver F5) |
| 8 | Suspensões por orçamento e instabilidade | **Confirmada** por imprensa; episódios datados em F1 e F2 |

## 2. Jornada na ótica do cidadão (bloco a)

| ID | Etapa e fala do cidadão | O que precisa ter | Canal e custo | Tempo ou espera | Decisões e desvios | Classe |
|---|---|---|---|---|---|---|
| E1 | **Preparar:** "preciso de passaporte; o que levo?" | CPF válido, documento de identificação, passaporte anterior; regularidade eleitoral e militar, quando exigível | Internet; cartório, Justiça Eleitoral ou órgão militar se houver pendência. Custo dessas regularizações [NÃO VERIFICADO] | Variável | **D1:** há pendência ou nome desatualizado? Menor precisa de autorização; urgência segue outra regra | FATO, A |
| E2 | **Pedir:** "preencho o formulário" | Dados pessoais e CPF | Site da PF, via gov.br | Até 10 min | Erro ou campo em branco atrasa a entrega; falsidade é crime (art. 299 do Código Penal) | FATO, A |
| E3 | **Pagar:** "pago a taxa" | Protocolo e cobrança | PagTesouro (Pix ou cartão), boleto ou DDA; R$ 257,25 | **W1:** Pix imediato segundo o gov.br; a FAQ da PF diz "10 min a 24 h úteis" para Pix e cartão e "24 a 72 h úteis" para boleto | Pagamento não compensado bloqueia o agendamento | FATO, A (prazo divergente) |
| E4 | **Agendar:** "escolho posto e horário" | Protocolo pago | Site da PF; sem custo extra identificado | **W2:** "entre 1 e 15 dias úteis" (gov.br) ou "entre 1 e 30 dias" (FAQ da PF) | Alerta eleitoral ou militar aparece aqui; a escolha do posto define o local da retirada. Sem vaga a tempo: atendimento sem agendamento, com comprovação (**D2**) | FATO, A |
| E5 | **Comparecer:** "levo os originais e tiro foto e digitais" | Documentos originais; autorização, se menor | Posto da PF, presencial e obrigatório; adicional de urgência ou perda gerado aqui | Espera estimada de até 20 min; atendimento de 5 a 20 min [VERIFICAR EM CAMPO] | **D3:** documentos aceitos? Se não, o cidadão volta com o que falta (retorno: INFERÊNCIA, M). Quem já tem biometria pode ter atendimento simplificado | FATO, A |
| E6 | **Esperar:** "já ficou pronto?" | Dados da solicitação | Consulta pela internet | **W3:** ver F5 | O documento só pode ser retirado quando a consulta indicar "disponível para entrega" | FATO, A |
| E7 | **Retirar:** "busco no mesmo posto" | Documento de identificação | Posto da PF; fila por ordem de chegada ou agendamento | Espera estimada de até 30 min; entrega de 2 a 5 min [VERIFICAR EM CAMPO] | **D4:** retirou em 90 dias? Se não, o passaporte é cancelado e a taxa se perde | FATO, A |

**Variações (sem detalhar a jornada):**

| Perfil | O que muda | Fonte |
|---|---|---|
| Menor de 18 anos | Autorização dos genitores ou responsável; documentos de autorização valem se lavrados há menos de um ano; menor de 5 anos leva foto 5x7; menor de 12 não coleta digitais | S2, S5 |
| Pessoa idosa, com deficiência, gestante, lactante, com criança de colo, obesa | Atendimento prioritário (Lei 10.048/2000) | S1 |
| Impedimento grave com viagem iminente | Atendimento ou entrega fora do posto, com autorização da chefia (IN 173, arts. 40, §1º, e 57) | S5 |
| Pessoa sem internet | O art. 39 da IN 173 prevê formulário e agendamento pela internet; canal assistido **não localizado** (lacuna) | S5 |
| Urgência (trabalho, estudo, saúde) | Entrega em 1 ou 2 dias úteis, adicional de R$ 77,17, só em algumas unidades; turismo não conta | S3 |
| Emergência | Passaporte de emergência, validade de até um ano | S1, S4 |
| Perda ou extravio | Comunicação de ocorrência e taxa majorada | S2, S5 |

## 3. Processos de bastidor (bloco b)

| Etapa | Linha de frente | Bastidor (ator + verbo + objeto) | Apoio (sistemas, contratos) | Passagem de bastão | Classe |
|---|---|---|---|---|---|
| E1 | Páginas da PF; lista individualizada de documentos | PF publica requisitos | Portal gov.br | Cidadão → cartório, Justiça Eleitoral, órgão militar | FATO, M |
| E2 | Formulário eletrônico | SINPA registra o pedido e gera protocolo e taxa | SINPA | Cidadão → PF (dados) | FATO, A |
| E3 | PagTesouro ou banco | Arrecadação informa o pagamento; SINPA detecta e vincula a guia ao protocolo; receita compõe o Funapol | PagTesouro; bases de arrecadação | Banco → Tesouro → PF (confirmação) | FATO, M |
| E4 | Agenda on-line | SINPA verifica automaticamente a situação eleitoral e militar e alerta o cidadão; unidades abrem vagas | SINPA; bases do TSE e do serviço militar | TSE e Serviço Militar → PF (regularidade) | FATO, A |
| E5 | Atendente do posto | Atendente confere dados, coleta ou confere biometria, cancela o passaporte anterior, digitaliza autorizações e informa a data provável; posto arquiva formulários por 5 anos; gestor local decide pedido de urgência | SINPA; equipamentos de coleta | Cidadão → PF (originais, devolvidos após conferência; biometria) | FATO, A |
| E6 | Consulta de andamento | Casa da Moeda produz, personaliza e transporta a caderneta; PF paga a produção | Contrato PF–Casa da Moeda (citado como nº 40/2022, 5º aditivo em ago./2026 [S], B) | PF → Casa da Moeda (dados) → posto (caderneta) | FATO, A para produção e transporte; M para o conteúdo trocado |
| E7 | Atendente de entrega | Atendente confere biometria e entrega; SINPA cancela o documento não retirado em 90 dias | SINPA | Posto → titular (caderneta, contra conferência ou recibo) | FATO, A |
| Contínuo, sem ligação com um cidadão | nenhuma | MJSP e governo federal liberam orçamento; Conselho Gestor administra o Funapol; PF contrata e paga a Casa da Moeda | Orçamento federal; LC 89/1997 | Governo → PF (crédito) → Casa da Moeda | FATO, M |

**Sem responsável identificado (lacunas):** quem analisa e libera o pedido entre o atendimento e a produção; quem opera e sustenta o SINPA; como a caderneta é transportada; quem trata divergências biométricas.

## 4. Evidências físicas (bloco c)

| Etapa | O que o cidadão vê, ouve, toca ou guarda | Ausências e verificação |
|---|---|---|
| E1 | Página do serviço no gov.br; lista de documentos; certidões | Não há telefone nem call center da PF para o serviço (S1) |
| E2 | Formulário eletrônico; protocolo | Aparência das telas [VERIFICAR EM CAMPO] |
| E3 | Cobrança (PagTesouro ou boleto); comprovante de pagamento, que o atendente pode pedir | Formato do comprovante [VERIFICAR EM CAMPO] |
| E4 | Confirmação de agendamento; alerta de pendência | E-mail de confirmação [NÃO VERIFICADO] |
| E5 | Posto, guichê, câmera, leitor de digitais, formulário de autorização; recibo, informativo ou mensagem com data provável de entrega, horário de retirada e aviso dos 90 dias (IN 173, art. 51) | Senha, sinalização, limpeza, acessibilidade real [VERIFICAR EM CAMPO] |
| E6 | Página de consulta com o status | Aviso ativo quando fica pronto **não localizado** |
| E7 | Documento de identificação; leitor de digitais; caderneta nova; recibo em casos específicos; passaporte anterior cancelado | Comprovante de entrega ao titular adulto [VERIFICAR EM CAMPO] |

## 5. Normativos aplicáveis (bloco d)

| Norma e dispositivo | O que obriga, e a quem | Etapas | Situação | Observação |
|---|---|---|---|---|
| [Decreto 5.978/2006](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/Decreto/D5978.htm), anexo, art. 5º | PF expede passaporte comum no território nacional | Todas | Vigente, redação do Decreto 8.374/2014 | [L] |
| Idem, art. 20 | Condições: nacionalidade, identidade, quitação militar, regularidade de voto, taxa, biometria, sem impedimento judicial | E1, E3, E5 | Vigente | [L] |
| Idem, arts. 21 e 27 | Requerimento pessoal; entrega ao titular; autorização para menor | E5, E7 | Vigente | [L] |
| Idem, art. 29 | Cancelamento do passaporte não retirado em 90 dias | E7 | Vigente | [L] |
| Idem, arts. 30 e 38 | Cobrança de taxa; validade máxima de 10 anos (comum) | E3 | Vigente | [L] |
| [IN DG/PF 173/2020](https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao/instrucao-normativa-173), arts. 3º a 18 | Condições, documentos e verificação automática nas bases | E1, E4, E5 | Alterada em 2023 e 2024 | [L] |
| Idem, arts. 39 a 51 | Formulário, agendamento, conferência, biometria, informações ao requerente | E2, E4, E5 | Idem | [L] |
| Idem, arts. 52 a 60 | Entrega em até 6 dias úteis, salvo alteração por ato do órgão central; urgência | E6, E7 | Idem; não verifiquei se há ato que altere o prazo | [L] |
| Portaria MJ 927/2015 | Valor da taxa majorada | E3, E5 | Citada pela PF; texto não aberto | M |
| [LC 89/1997](https://planalto.gov.br/ccivil_03/Leis/LCP/Lcp89.htm), art. 3º, I, "a" | Taxa de documento de viagem é receita do Funapol | E3 | Artigo com redação de 2026 (Lei 15.480/2026) | [L] |
| Lei 14.534/2023 | CPF como número identificador; CPF suspenso, cancelado ou nulo impede a emissão, segundo a PF | E1, E5 | Citada pela PF | Texto não aberto |
| Lei 10.048/2000 | Atendimento prioritário | E5, E7 | Citada no gov.br | Texto não aberto |
| Lei 13.460/2017 | Direitos e diretrizes de atendimento ao usuário | Todas | Citada no gov.br e na IN 173 | Dispositivos [NÃO VERIFICADO] |
| Lei 13.709/2018 (LGPD) | Tratamento de dados pessoais e biométricos pela PF | E2, E5, E6 | Aplicação é interpretação minha | Dispositivos [NÃO VERIFICADO] |
| Lei 13.146/2015 | Acessibilidade do site e do posto | E2, E5, E7 | Interpretação minha | Dispositivos [NÃO VERIFICADO] |
| Lei 14.129/2021 | Princípios de governo digital | E2 a E4, E6 | Interpretação minha | Dispositivos [NÃO VERIFICADO] |

**Divergência entre normas:** o Decreto (art. 21, §1º, I) exige a presença de genitor ou responsável na entrega a menor de 18 anos; a IN 173 (art. 51, V, "b") a dispensa a partir dos 16.

## 6. Fail points (bloco e)

| ID | Etapa e linha onde nasce | O que falha, causa e efeito | Data e frequência | Evidência | Classe |
|---|---|---|---|---|---|
| F1 | E6, processos de apoio | Produção suspensa por falta de orçamento; atendimento continua, sem previsão de entrega | **2017** (a partir de junho) [S]; **2022** (19/11, retomada no fim de dezembro) [S]; **2025** (noticiada em 06/11) [L]. Recorrente | Imprensa (S6, S11, S12) | FATO, M |
| F2 | E5 e E7, apoio | Sistema instável; quem tinha atendimento ou retirada não foi atendido; causa não divulgada | 20 e 21/01/2026; episódio datado | Imprensa com nota da PF [L] (S7) | FATO, M |
| F3 | E4, bastidor | Espera por vaga de até 30 dias, conforme a procura | Contínuo; distribuição por posto não obtida | Dado oficial [L] (S3) | FATO, A para a faixa |
| F4 | E2 e E3, fora do serviço | Intermediários anunciados cobram até R$ 149; cidadão paga achando ser a taxa oficial e entrega dados | Noticiado em 22/09/2024; PF informou monitorar | Imprensa [L] (S8) | FATO, M |
| F5 | E6, linha de frente | Informação oficial divergente: IN 173 diz "até seis dias úteis"; FAQ da PF, "a partir de 6"; gov.br, "entre 6 e 10" | Constatado em 04/12/2026 | Documentos oficiais [L] (S1, S3, S5) | FATO, A; efeito sobre o cidadão é INFERÊNCIA |
| F6 | E6, apoio | Atraso de confecção atribuído à Casa da Moeda; criança perdeu a viagem; União condenada | **Fato de 2016**, julgado em recurso em 2026. Isolado | Decisão judicial noticiada [L] (S9) | FATO, M |
| F7 | E4 e E5, apoio e cidadão | Pendência eleitoral, militar ou de CPF, ou divergência cadastral, impede ou atrasa a emissão | Frequência [NÃO VERIFICADO] | Regra oficial [L] (S2, S5) | INFERÊNCIA, M |
| F8 | E5, cidadão | Documento recusado ou autorização de menor incompleta ou vencida | Frequência [NÃO VERIFICADO] | Regra oficial [L] (S2, S5) | INFERÊNCIA, M |
| F9 | E7, cidadão | Não retirada em 90 dias: cancelamento e perda da taxa | Frequência [NÃO VERIFICADO] | Regra oficial [L] (S1, S4) | FATO (regra), A |
| F10 | E1 a E6, linha de frente | Sem call center para o serviço; dúvida depende de páginas, posto ou ouvidoria | Contínuo | Dado oficial [L] (S1) | FATO; tratar como falha é INFERÊNCIA, M |

**Pontos de espera:** W1 (compensação), W2 (vaga), W3 (produção e transporte).
**Pontos de decisão:** D1 (pendências), D2 (urgência), D3 (documentos aceitos), D4 (retirada em 90 dias).

**Alerta sobre F1:** não encontrei a data de retomada de 2025. No mesmo dia da suspensão noticiada (06/11/2025) há notícia de liberação de R$ 60 milhões, frente a R$ 97,5 milhões pedidos [S]. Não localizei suspensão em vigor em dezembro de 2026, o que não prova que não exista.

## 7. Matriz do blueprint

| Linha | E1 Preparar | E2 Formulário | E3 Pagar | E4 Agendar | E5 Atendimento | E6 Aguardar | E7 Retirar |
|---|---|---|---|---|---|---|---|
| **Evidências físicas** | Lista de documentos | Tela, protocolo | Cobrança, comprovante | Confirmação, alerta | Posto, guichê, recibo | Página de status | Caderneta |
| **Ações do cidadão** | Reúne e regulariza | Preenche | Paga (W1) | Escolhe posto (W2) | Apresenta, coleta biometria | Consulta (W3) | Retira |
| *Linha de interação* | | | | | | | |
| **Linha de frente** | Site da PF | Formulário web | PagTesouro, banco | Agenda web | Atendente | Consulta web | Atendente |
| *Linha de visibilidade* | | | | | | | |
| **Bastidor** | PF publica requisitos | SINPA gera protocolo | PF identifica pagamento | SINPA checa regularidade; unidade abre vagas | Digitaliza, arquiva, cancela antigo | Casa da Moeda produz e transporta | Posto guarda; SINPA cancela após 90 dias |
| *Linha de interação interna* | | | | | | | |
| **Processos de apoio** | Cartórios, TSE, órgão militar, Receita | SINPA | Arrecadação, Funapol | Bases eleitoral e militar | SINPA, biometria | Contrato, orçamento | SINPA, biometria |
| **Normativos** | Dec. art. 20; IN arts. 3º a 18 | IN art. 39 | Dec. art. 30; LC 89 | IN arts. 12 e 39 | Dec. art. 21; IN arts. 40 a 51 | IN art. 52 | Dec. arts. 21 e 29; IN arts. 52 a 57 |
| **Fail points** | F7, F10 | F4 | F4 | F3, F7 | F2, F8 | F1, F5, F6 | F2, F9 |

## 8. Diagrama do fluxo

```mermaid
flowchart TD
  E1["E1 Preparar documentos"] --> D1{"D1 Pendência?"}
  D1 -- sim --> R["Regularizar (F7)"] --> E1
  D1 -- não --> E2["E2 Formulário (F4)"]
  E2 --> E3["E3 Pagar taxa (F4)"]
  E3 --> W1(["W1 Compensação"])
  W1 --> E4["E4 Agendar (F3, F7)"]
  E4 --> D2{"D2 Urgência comprovada?"}
  D2 -- sim --> E5
  D2 -- não --> W2(["W2 Espera por vaga"])
  W2 --> E5["E5 Atendimento presencial (F2)"]
  E5 --> D3{"D3 Documentos aceitos?"}
  D3 -- "não (F8)" --> E1
  D3 -- sim --> W3(["W3 Produção e transporte (F1, F6)"])
  W3 --> E6["E6 Consultar andamento (F5)"]
  E6 --> D4{"D4 Retirou em 90 dias?"}
  D4 -- sim --> E7["E7 Passaporte em mãos"]
  D4 -- "não (F9)" --> X["Cancelado, taxa perdida"]
```

## 9. Lacunas e plano de verificação em campo

**Lacunas:**

- volume anual de pedidos, tempo real por posto e taxa de retorno;
- processo interno entre o atendimento e a Casa da Moeda, e a logística de transporte;
- auditoria do TCU ou da CGU sobre o serviço (as buscas só trouxeram achados sobre a gestão geral da Casa da Moeda);
- data de retomada após novembro de 2025 e situação orçamentária de 2026;
- dados de ouvidoria e a voz do usuário;
- canal para quem não tem internet.

**Roteiro de observação no site:** registrar cada tela de E2 a E4, as mensagens de erro, a mensagem de pagamento não compensado, as vagas disponíveis em três postos e a tela de status.

**Roteiro de observação no posto:** sinalização, senha, filas por horário, tempo de espera e de atendimento, motivos de recusa, acessibilidade, o que é entregue ao cidadão ao final e como se faz a retirada.

**Pedido via LAI à PF:**

1. Quantos passaportes comuns foram pedidos, emitidos, recusados e cancelados por não retirada, por ano, de 2022 a 2026?
2. Qual o tempo médio e o percentil 90 entre pagamento, atendimento e disponibilidade para entrega, por posto?
3. Quais as etapas internas e os responsáveis entre o atendimento e a produção?
4. Quais as indisponibilidades do SINPA em 2025 e 2026, com duração e causa?
5. Quais os períodos de suspensão de produção e as datas de retomada?
6. Há ato vigente que altere o prazo do art. 52 da IN 173?
7. Qual o contrato vigente com a Casa da Moeda, com prazos e níveis de serviço?

**Perguntas para usuários:** como descobriu o que levar? Chegou a usar site não oficial? Quanto esperou por vaga? Precisou voltar ao posto? Como soube que o passaporte estava pronto? O que gerou mais dúvida?

## 10. Referências (acesso em 04/12/2026)

**Lidas:**

- S1: [gov.br, Obter passaporte](https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro) (modificada em 27/11/2026)
- S2: [PF, Documentação necessária](https://www.gov.br/pf/pt-br/assuntos/passaporte/documentacao/lista-brasileiro)
- S3: [PF, Qual é o prazo de entrega?](https://www.gov.br/pf/pt-br/assuntos/passaporte/suporte/duvidas_/inicio/prazo-de-entrega)
- S4: [Decreto 5.978/2006](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/Decreto/D5978.htm)
- S5: [IN DG/PF 173/2020](https://www.gov.br/pf/pt-br/assuntos/passaporte/legislacao/instrucao-normativa-173) (lidos os primeiros 40 mil caracteres, que cobrem o passaporte comum)
- S6: [Gazeta Digital, suspensão, 06/11/2025](https://www.gazetadigital.com.br/editorias/brasil/emissao-de-passaportes-e-suspensa-em-todo-o-brasil-saiba-mais-detalhes/827622)
- S7: [Correio Braziliense, sistema fora do ar, 21/01/2026](https://www.correiobraziliense.com.br/brasil/2026/01/7337594-apos-dois-dias-fora-do-ar-emissao-de-passaportes-na-pf-e-normalizada.html)
- S8: [O Povo, sites intermediários, 22/09/2024](https://www.opovo.com.br/noticias/brasil/2024/09/22/pf-monitora-sites-que-cobram-taxa-para-intermediar-obtencao-de-passaporte.html)
- S9: [ConJur, indenização por atraso, 16/02/2026](https://conjur.com.br/2026-fev-16/atraso-na-emissao-de-passaporte-gera-indenizacao-por-danos-morais/) (AC 0014705-64.2016.4.03.6000)
- S10: [LC 89/1997](https://planalto.gov.br/ccivil_03/Leis/LCP/Lcp89.htm) (lido o início)

**Vistas apenas no resumo do buscador:**

- S11: [Correio Braziliense, suspensão de 2022](https://www.correiobraziliense.com.br/brasil/2022/11/5052937-falta-de-verba-suspende-emissao-de-passaportes-a-partir-deste-sabado-19.html)
- S12: [Jornal de Alagoas, retomada em 2017](https://www.jornaldealagoas.com.br/nacional/2017/07/24/694-casa-da-moeda-deve-retomar-nesta-segunda-feira-confecco-de-passaportes)
- S13: [Mixvale, verba extra, 06/11/2025](https://www.mixvale.com.br/2025/11/06/pf-recebe-verba-extra-de-r-60-milhoes-para-evitar-suspensao-de-passaportes-no-brasil/)
- S14: [Atlas Público, aditivo ao contrato com a Casa da Moeda](https://atlaspublico.com.br/noticias/policia-federal-adiciona-315-mil-passaportes-ao-contrato-77330) (a página não carregou)

## Checagem final

- **Camadas por etapa:** as sete etapas têm jornada, bastidor, evidência, norma e fail point, ou a lacuna declarada.
- **Responsáveis:** os processos sem responsável estão listados ao fim da seção 3.
- **AS-IS:** nenhuma melhoria foi proposta.
- **Datas:** episódios antigos estão datados; F6 é de 2016, apesar da notícia de 2026.
