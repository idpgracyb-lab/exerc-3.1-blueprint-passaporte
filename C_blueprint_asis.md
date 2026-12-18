# Service Blueprint AS-IS: emissão do passaporte comum pela Polícia Federal

**Serviço:** emissão do passaporte comum. **Órgão:** Polícia Federal (PF). **Canal:** internet (gov.br e site da PF) e posto presencial.
**Cidadão acompanhado:** adulto tirando o primeiro passaporte, no Brasil, no prazo normal.
**Retrato em:** 18/12/2026.

**De onde vem:** as decisões são da sessão registrada em [C_grill_transcript.md](C_grill_transcript.md) (R1 a R8); os fatos vêm de [B_relatorio_assistente_v3.md](B_relatorio_assistente_v3.md), que traz as fontes. O retrato se apoia em normas e páginas oficiais: nada foi observado em um posto.

**Legenda:** ⚠ = ponto de falha; **⚠ CRÍTICO** = um dos três priorizados (R5); **❓ LACUNA** = passo sem responsável identificado em fonte pública (R6).

## Matriz

| Camada \ Etapa | E0. Percebe a necessidade | E1. Prepara documentos | E2. Preenche o formulário | E3. Paga a taxa | E4. Agenda | E5. Comparece ao posto | E6. Aguarda a produção | E7. Retira |
|---|---|---|---|---|---|---|---|---|
| **Evidências Físicas** | Viagem marcada ou exigência de visto, estudo ou trabalho | Lista de documentos no site; identidade, CPF, certidões | Tela de login gov.br; formulário; número de protocolo | Cobrança (Pix, cartão ou boleto); comprovante | Confirmação do agendamento | Guichê, câmera, leitor de digitais; recibo com a data prevista | Página de andamento; e-mail de aviso | Caderneta do passaporte |
| **Ações do Cidadão** | Decide viajar e descobre que precisa de passaporte | Reúne documentos e regulariza pendências | Entra no gov.br e preenche o pedido | Paga R$ 257,25 | Escolhe posto, dia e horário | Leva os originais, faz foto e digitais | Consulta o andamento e espera | Apresenta a identidade, confere os dados e recebe |
| ***— Linha de Interação —*** | | | | | | | | |
| **Frontstage** (visível) | — | Sites da PF e do gov.br | Tela de login e formulário novo da PF | Tela de pagamento | Agenda na internet | Atendente confere documentos e coleta foto e digitais | Consulta na internet e e-mail de aviso | Atendente de entrega confere a identidade e entrega |
| ***— Linha de Visibilidade —*** | | | | | | | | |
| **Backstage** (invisível, PF) | — | PF publica os requisitos | SINPA registra o pedido e gera o protocolo | SINPA vincula o pagamento ao protocolo | Gestor do posto publica as vagas no SINPA | Consultas a SINPA, STI-MAR, AFIS e às bases eleitoral e militar. **❓ LACUNA:** quem analisa um alerta e decide | **❓ LACUNA (passagem de E5 para E6):** quem libera o pedido e como os dados chegam à Casa da Moeda. **❓ LACUNA (passagem de E6 para E7):** como o posto recebe e confere as cadernetas | SINPA registra a entrega e cancela o não retirado após 90 dias. **❓ LACUNA:** destino do passaporte não retirado |
| ***— Linha de Interação Interna —*** | | | | | | | | |
| **Processos de Suporte** (terceiros) | — | Justiça Eleitoral, Serviço Militar e Receita Federal (CPF) | Login gov.br autentica e envia CPF e nascimento | PagTesouro e bancos processam o pagamento | — | Justiça Eleitoral e Serviço Militar mantêm as bases consultadas | Casa da Moeda fabrica, personaliza e distribui a caderneta | — |
| **⚠ Fail points** | — | ⚠ F4 pendência eleitoral, militar ou de CPF | **⚠ CRÍTICO** F2 sistema fora do ar; ⚠ F5 não consegue entrar no gov.br; ⚠ F6 site intermediário | **⚠ CRÍTICO** F2; ⚠ F6 | **⚠ CRÍTICO** F3 sem vaga ou vaga distante; **⚠ CRÍTICO** F2 | **⚠ CRÍTICO** F2; ⚠ F7 documento recusado; ⚠ F4 | **⚠ CRÍTICO** F1 falta de verba; **⚠ CRÍTICO** F2 | **⚠ CRÍTICO** F2; ⚠ F8 não retira em 90 dias |

**Sistemas da PF citados:** SINPA (passaportes), STI-MAR (alertas de tráfego internacional) e AFIS (comparação de digitais).

## Como as linhas foram traçadas

- **Linha de Interação:** separa o que o cidadão faz das telas e pessoas com que ele lida. A primeira interação com o serviço só acontece em E1, nos sites; em E0 a PF ainda não participa (R1).
- **Linha de Visibilidade:** no posto, o atendente, a conferência de documentos e a coleta ficam acima. As consultas aos sistemas ficam abaixo, porque o cidadão percebe a espera, mas não sabe o que está sendo consultado (R3).
- **Linha de Interação Interna:** a PF fica no bastidor e os terceiros ficam no suporte. Por isso a Casa da Moeda está no suporte, embora faça a parte principal de E6 (R4). As telas do gov.br e do pagamento são visíveis; o processamento por trás delas é suporte.

## Pontos de falha

| ID | Ponto de falha | Etapa | Onde nasce | Efeito para o cidadão | Evidência |
|---|---|---|---|---|---|
| **F1** | **⚠ CRÍTICO: falta de verba para a produção** | E6 | Suporte | O passaporte não é produzido e não há previsão | Suspensões em 2017 e 2022; em 2025, notícias contraditórias |
| **F2** | **⚠ CRÍTICO: sistema da PF fora do ar** | E2 a E7 | Bastidor | Não pede, não agenda, não é atendido ou não retira | Abril de 2024 e janeiro de 2026 |
| **F3** | **⚠ CRÍTICO: sem vaga ou vaga distante** | E4 | Bastidor | Espera com a taxa já paga | A PF declara espera de até 30 dias |
| F4 | Pendência eleitoral, militar ou de CPF | E1, E5 | Suporte | Precisa regularizar fora da PF antes de seguir | Previsto em norma; sem números |
| F5 | Não consegue entrar no gov.br | E2 | Suporte | Não chega ao formulário novo | Risco possível desde 14/12/2026; nenhum caso localizado |
| F6 | Site intermediário cobra por serviço gratuito | E2, E3 | Ação do cidadão | Paga a mais e entrega seus dados | Noticiado em 2024 |
| F7 | Documento recusado no posto | E5 | Ação do cidadão | Volta a E1 e refaz o agendamento | Previsto em norma; sem números |
| F8 | Não retira em 90 dias | E7 | Ação do cidadão | Passaporte cancelado e taxa perdida | Regra oficial; sem números |

Os três críticos foram escolhidos porque têm a evidência mais forte e travam o cidadão mesmo quando ele fez tudo certo (R5).

## Lacunas a verificar com a PF

| Etapa | Coluna na matriz | O que não foi encontrado |
|---|---|---|
| E5 | E5 | Quem analisa um alerta de segurança e decide sobre o pedido |
| E5 para E6 | E6 | Quem libera o pedido e como os dados chegam à Casa da Moeda |
| E6 para E7 | E6 | Como o posto recebe e confere as cadernetas |
| E7 | E7 | O que acontece com o passaporte que ninguém retirou |

## Notas de desvio

Ficam fora das colunas, por decisão de R2 e R7:

- **Renovação:** se as digitais já estão no SINPA e os dados não mudaram, o atendimento é simplificado e dispensa a apresentação de documentos.
- **Menor de idade:** exige autorização dos genitores e conta gov.br própria.
- **Urgência:** depende de comprovação, decisão do posto e taxa adicional.
- **Formulário antigo:** a página da PF ainda mostra o botão "Não possui gov.br", que leva a ele. A regra de uso não foi publicada.

## Limites

A matriz mostra a operação prescrita em norma e declarada pela PF. Tempos, volumes, frequência das falhas e o que acontece de fato em cada posto precisam de observação em campo. Este é o AS-IS: não há proposta de melhoria.
