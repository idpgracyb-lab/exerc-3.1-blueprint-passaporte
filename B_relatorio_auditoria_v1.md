AUDITORIA RIGOROSA DO SERVICE BLUEPRINT AS-IS
Serviço: Emissão do passaporte comum pela Polícia Federal

Modelo de IA responsável pela auditoria: M365 Copilot, baseado no modelo GPT-5 Chat.

Documento auditado: Service Blueprint AS-IS: emissão do passaporte comum pela Polícia Federal (relatório v1)

Data de referência da auditoria: 18/12/2026.

1. Parecer executivo

Veredito: APROVAÇÃO NÃO RECOMENDADA SEM CORREÇÕES SUBSTANTIVAS.

O relatório apresenta uma boa estrutura inicial e identifica corretamente diversas etapas da jornada do cidadão. Entretanto, contém erros de interpretação normativa, lacunas operacionais relevantes, processos de bastidor insuficientemente representados e fail points que poderiam ter sido identificados diretamente nas normas oficiais consultadas.

A principal fragilidade está na transformação de uma descrição geral do serviço em um efetivo Service Blueprint AS-IS.

Embora o relatório reconheça algumas lacunas, deixa de representar procedimentos internos expressamente previstos na Instrução Normativa DG/PF nº 173/2020. Também confunde, em determinados momentos, regras administrativas, condições excepcionais e práticas operacionais comprovadas.

Critério de auditoria: considerei falha apenas uma inexatidão, omissão ou fragilidade que prejudique a compreensão da operação, dos controles, das responsabilidades, das evidências ou dos riscos do serviço.

Não contabilizei problemas cosméticos.

As falhas estão classificadas em:

EF: erro factual ou interpretação incorreta.
BO: bastidor operacional omitido ou incompleto.
EN: evidência física ou normativa ausente.
FP: fail point não identificado.
FS: fragilidade de fonte ou inferência.

Uma omissão reconhecida pelo próprio relatório continua sendo considerada falha quando impede a compreensão operacional do serviço.

2. Falhas identificadas
A. Erros factuais e interpretações inadequadas
F1. Tratamento excessivamente genérico da autorização de menores

Tipo: EF | Gravidade: Alta

Trecho:

“Menor de 18 anos | Autorização dos genitores ou responsável”

Falha: A descrição não representa adequadamente as diferenças operacionais entre menores de 16 anos, menores entre 16 e 18 anos, emancipados e situações em que os genitores não comparecem.

Os arts. 20 a 24 e 33 da IN 173/2020 estabelecem condições distintas, inclusive a possibilidade de comparecimento desacompanhado em determinadas circunstâncias.

Justificativa: As diferenças alteram documentos, controles de identidade, responsáveis presentes e decisões do atendente. Não são meras particularidades documentais.

F2. Omissão de requisito obrigatório no atendimento simplificado

Tipo: EF | Gravidade: Média

Trecho:

“Quem já tem biometria pode ter atendimento simplificado.”

Falha: O relatório não apresenta as condições necessárias para essa modalidade.

O art. 46 da IN 173 estabelece requisitos relativos ao cadastro biométrico e à ausência de alterações nos dados pessoais impressos no passaporte anterior.

Além disso, atendidos os requisitos normativos, o procedimento simplificado é obrigatório, ressalvadas as exceções previstas.

Justificativa: O texto apresenta como possibilidade genérica aquilo que possui critérios e consequências operacionais definidos.

F3. Representação incompatível com o procedimento de urgência

Tipo: EF | Gravidade: Alta

Trecho:

“D2 -- sim --> E5”

No diagrama, a decisão sobre urgência conduz diretamente ao atendimento presencial.

Falha: O fluxo sugere que comprovar urgência equivale a obter acesso imediato ao atendimento.

A PF condiciona o atendimento sem agendamento à comprovação documental da necessidade, e a emissão urgente depende de avaliação específica.

Justificativa: Faltam as decisões administrativas sobre aceitação da justificativa, disponibilidade de unidade e autorização do procedimento excepcional.

F4. Falta de distinção adequada entre urgência e emergência

Tipo: EF | Gravidade: Alta

Trechos:

“Urgência (trabalho, estudo, saúde) | Entrega em 1 ou 2 dias úteis”

“Emergência | Passaporte de emergência, validade de até um ano”

Falha: O relatório não explicita que são modalidades operacionais diferentes.

O passaporte comum com entrega urgente e o passaporte de emergência não possuem necessariamente o mesmo processo de fabricação.

O art. 81 da IN 173 determina que o passaporte de emergência seja confeccionado no próprio posto da PF. O art. 83 estabelece prazo específico de entrega.

Justificativa: Essa distinção modifica o bastidor, os recursos necessários e as dependências produtivas.

F5. Risco de interpretação incorreta sobre turismo

Tipo: EF | Gravidade: Alta

Trecho:

“Turismo não conta.”

Falha: A afirmação aparece na variação relativa à urgência, mas o relatório não esclarece que a regulamentação do passaporte de emergência foi alterada.

A redação do art. 80, § 3º, introduzida pela IN 261/2023, admite passaporte de emergência para finalidade turística quando comprovada a necessidade de obtenção do documento em prazo inferior ao de chegada do passaporte comum, mesmo com entrega urgente.

Justificativa: Sem essa distinção, o relatório pode levar à conclusão incorreta de que turismo é impedimento absoluto para qualquer procedimento excepcional.

F6. Ausência do marco inicial explícito dos 90 dias

Tipo: EF | Gravidade: Média

Trecho:

“D4: retirou em 90 dias?”

Falha: O diagrama não esclarece o início da contagem.

O prazo de 90 dias é contado a partir do atendimento presencial de solicitação, não da data em que a caderneta fica disponível.

Justificativa: O marco temporal é essencial para compreender o risco efetivo de cancelamento, especialmente quando há atrasos de produção.

F7. Representação insuficiente do prazo de entrega

Tipo: EF | Gravidade: Média

Trecho:

“F5: as fontes oficiais divergem sobre o prazo de entrega.”

Falha: A divergência foi identificada corretamente, mas não foi analisada com precisão normativa.

O art. 52 estabelece prazo de até seis dias úteis e admite alteração excepcional por ato do órgão central, com definição das localidades e do período abrangido.

A orientação administrativa da PF, por sua vez, informa disponibilidade normalmente a partir de seis dias úteis.

Justificativa: Uma auditoria rigorosa deveria distinguir prazo normativo, estimativa operacional e eventual ato excepcional. Apontar divergência sem investigar essa possibilidade deixa a análise incompleta.

B. Etapas de bastidor omitidas
F8. Omissão de verificações nas bases de segurança

Tipo: BO | Gravidade: Crítica

Trecho:

“SINPA verifica automaticamente a situação eleitoral e militar.”

Falha: O blueprint não representa verificações em outras bases relevantes.

O art. 100 da IN 173 prevê verificações automáticas no:

Sistema Nacional de Tráfego Internacional, módulo de alertas e restrições (STI-MAR);
Sistema Automatizado de Comparação de Impressões Digitais (AFIS);
Sistema Nacional de Passaportes (SINPA).

Justificativa: São controles centrais para a emissão e entrega. Sua ausência transforma um processo de verificação administrativa e de segurança em uma simples conferência documental.

F9. Ausência do tratamento de impedimentos identificados nas verificações

Tipo: BO | Gravidade: Crítica

Trecho:

“D3: documentos aceitos?”

Falha: A decisão reduz o atendimento à aceitação documental.

Não há ramo específico para resultados de alertas, restrições judiciais ou inconsistências nas verificações de segurança.

Justificativa: A documentação pode estar correta e, ainda assim, existir impedimento à emissão. O processo precisa diferenciar essas situações, suas decisões e os respectivos encaminhamentos.

F10. Omissão do procedimento de contingência para consulta eleitoral e militar

Tipo: BO | Gravidade: Alta

Trecho:

“SINPA checa regularidade.”

Falha: O relatório não descreve o tratamento de indisponibilidade das bases externas.

O art. 45 da IN 173 admite comprovação mediante declaração do requerente ou documentação apropriada quando a consulta automática estiver indisponível ou houver problema de integração.

Justificativa: A contingência é particularmente importante porque o relatório identifica indisponibilidade de sistemas como um dos principais riscos do serviço.

F11. Verificação biométrica de entrega tratada superficialmente

Tipo: BO | Gravidade: Alta

Trecho:

“Atendente confere biometria e entrega.”

Falha: Não foi representado o procedimento alternativo quando a conferência biométrica é impossível.

O art. 53 prevê entrega por assinatura de recibo, que deve ser arquivado por cinco anos, em situações específicas.

Justificativa: Trata-se de um processo de contingência normativamente definido, com evidência documental e obrigação de arquivamento.

F12. Omissão da gestão operacional das vagas

Tipo: BO | Gravidade: Alta

Trecho:

“Unidades abrem vagas.”

Falha: O relatório não representa os mecanismos de gerenciamento estabelecidos no art. 96 da IN 173.

Entre eles estão a possibilidade de reserva de até 5% dos horários para situações específicas, a manutenção da capacidade de atendimento e a comunicação de anormalidades relevantes.

Justificativa: A disponibilidade de vagas é um dos principais fail points identificados. Portanto, seus controles e responsáveis não poderiam ficar fora do bastidor.

F13. Omissão da habilitação dos operadores do SINPA

Tipo: BO | Gravidade: Média

Trecho:

“Quem opera e sustenta o SINPA” é apresentado como lacuna.

Falha: Embora seja legítimo desconhecer qual equipe técnica sustenta o sistema, o relatório ignora um controle operacional conhecido.

O art. 101 da IN 173 exige habilitação prévia para utilização do SINPA.

Justificativa: O blueprint deveria representar o controle de acesso e habilitação dos atendentes, sem especular sobre a equipe responsável pela infraestrutura.

F14. Gestão de erros de ofício ausente

Tipo: BO | Gravidade: Alta

Trecho:

“D3: documentos aceitos?”

Falha: Não existe fluxo para erro de identificação constatado depois da confirmação dos dados ou da confecção.

Os arts. 89 e 92 da IN 173 estabelecem procedimentos para correção, registro e nova emissão.

Justificativa: A operação não termina com a simples aceitação inicial dos documentos. Erros podem exigir cancelamento e reprocessamento.

F15. Gestão de erros de fabricação ausente

Tipo: BO | Gravidade: Alta

Trecho:

“Casa da Moeda produz, personaliza e transporta a caderneta.”

Falha: O relatório não representa identificação, registro e tratamento de erros de fabricação.

O art. 93 da IN 173 prevê solicitação de novo documento sem custo ao requerente, em caráter de urgência.

Justificativa: A produção não pode ser modelada apenas como uma passagem linear da PF para a Casa da Moeda e desta para o posto.

F16. Ausência de controles de encerramento relativos a documentos cancelados

Tipo: BO | Gravidade: Média

Trecho:

“SINPA cancela o documento não retirado em 90 dias.”

Falha: O blueprint não contempla o tratamento posterior de documentos recolhidos e cancelados.

O art. 98 da IN 173 prevê encaminhamento para incineração em determinadas situações, após registros no sistema.

Justificativa: A operação do serviço também inclui a destinação controlada de documentos, embora os procedimentos específicos de passaportes não retirados ainda precisem ser verificados.

F17. Ausência de diligência especial antes da entrega

Tipo: BO | Gravidade: Média

Trecho:

“E7: atendente confere biometria e entrega.”

Falha: O modelo não contempla a hipótese especial do art. 58 da IN 173.

O dispositivo exige diligências mínimas antes da entrega do primeiro passaporte comum a determinados menores de 12 anos, nascidos no Brasil, filhos de estrangeiros não residentes.

Justificativa: É uma exceção que introduz uma etapa de verificação e possíveis decisões adicionais.

C. Evidências físicas e normativos relevantes omitidos
F18. Omissão das evidências materiais de cancelamento do passaporte anterior

Tipo: EN | Gravidade: Alta

Trecho:

“Cancela o passaporte anterior.”

Falha: Não há representação completa das evidências produzidas.

O art. 50 prevê cancelamento no SINPA, inutilização da página correspondente à assinatura mediante anotação ou carimbo e devolução do documento cancelado.

Justificativa: Essas ações produzem evidências físicas e eletrônicas fundamentais ao controle do processo.

F19. Tratamento incompleto das autorizações de menores como evidências

Tipo: EN | Gravidade: Alta

Trecho:

“Digitaliza autorizações e posto arquiva formulários por 5 anos.”

Falha: O relatório não explicita suficientemente os documentos e controles envolvidos.

O art. 26 exige recolhimento, digitalização, anexação ao SINPA e arquivamento físico das autorizações e procurações aplicáveis.

Justificativa: São objetos distintos, com funções de comprovação e rastreabilidade relevantes. O blueprint deveria representar sua circulação e guarda.

F20. Omissão do recibo de entrega em contingência biométrica

Tipo: EN | Gravidade: Alta

Trecho:

“Recibo em casos específicos.”

Falha: A evidência não é associada ao cenário que a torna obrigatória.

O art. 53 determina assinatura e arquivamento do recibo quando a entrega ocorrer sem conferência biométrica nas condições previstas.

Justificativa: O recibo é um controle substitutivo, não apenas um documento eventual.

F21. Omissão de documentação sobre erros de produção

Tipo: EN | Gravidade: Média

Trecho:

“E7: caderneta nova.”

Falha: Não foram incluídos registros de erro de ofício, falha de fabricação ou solicitação de documento corrigido.

Os arts. 92 e 93 indicam mecanismos específicos de registro e reemissão.

Justificativa: Esses registros precisam ser tratados como evidências da operação em situações de exceção.

F22. Ausência de dispositivos normativos operacionais relevantes

Tipo: EN | Gravidade: Alta

Trecho:

“IN 173, arts. 52 a 60.”

Falha: A matriz normativa não contempla adequadamente dispositivos posteriores diretamente relacionados à operação do passaporte comum.

Destacam-se:

Arts. 87 a 91: alterações de registros;
Arts. 92 a 94: erros de ofício e fabricação;
Arts. 95 e 96: gestão do atendimento;
Art. 100: verificações automáticas;
Art. 101: habilitação para uso do SINPA.

Justificativa: Não se trata de ampliar artificialmente a legislação. Esses dispositivos regulam atividades e controles diretamente pertinentes ao blueprint.

F23. Ausência de instrumentos oficiais de avaliação da experiência

Tipo: EN | Gravidade: Média

Trecho:

“Dados de ouvidoria e a voz do usuário” são lacunas.

Falha: O relatório não identifica a pesquisa de satisfação disponibilizada pela própria PF como evidência e instrumento operacional de monitoramento.

A pesquisa contempla acesso à informação, facilidade de preenchimento e agendamento, instalações, tempos de espera e prazo total de recebimento.

Justificativa: O instrumento já permite identificar dimensões observadas pela administração. A existência da pesquisa não comprova disponibilidade pública de resultados, que permanece uma questão distinta.

D. Fail points não identificados
F24. Incompatibilidade entre documentos e cadastro biométrico

Tipo: FP | Gravidade: Alta

Trecho:

“F8: documento recusado ou autorização incompleta.”

Falha: Não foi criado fail point específico para falha ou inconsistência na conferência biométrica.

O art. 46 prevê exceções ao procedimento simplificado.

Justificativa: Esse problema pode exigir mudança de modalidade de atendimento, mesmo quando a documentação apresentada está correta.

F25. Não identificação de pagamento incorreto

Tipo: FP | Gravidade: Alta

Trecho:

“Pagamento não compensado bloqueia o agendamento.”

Falha: O risco identificado é restrito ao tempo de compensação.

A PF também orienta sobre pagamentos com valores incorretos, divergências de código de barras e protocolos que não correspondem ao pagamento.

Justificativa: São falhas distintas da simples demora bancária e podem exigir novo pagamento ou procedimento de devolução.

F26. Não identificação de erro no CPF do formulário

Tipo: FP | Gravidade: Média

Trecho:

“Erro ou campo em branco atrasa a entrega.”

Falha: O texto generaliza consequências de erros de preenchimento.

A PF diferencia erros de CPF de outros campos. Determinados erros permitem prosseguir com o protocolo, enquanto outros exigem providências específicas.

Justificativa: O blueprint deveria incluir pelo menos um ponto de decisão para distinguir erros corrigíveis no atendimento daqueles que afetam o protocolo ou seu vínculo com o pagamento.

F27. Falha na produção personalizada do passaporte

Tipo: FP | Gravidade: Alta

Trecho:

“F6: atraso de confecção atribuído à Casa da Moeda.”

Falha: O relatório considera atraso produtivo, mas não erro de fabricação como categoria própria.

A IN 173 prevê falha na fabricação e divergência entre os dados confirmados no SINPA e os efetivamente impressos.

Justificativa: Atraso e defeito são falhas diferentes, com efeitos, evidências e procedimentos corretivos próprios.

F28. Falta de identificação de erro descoberto na entrega

Tipo: FP | Gravidade: Alta

Trecho:

“E7: retira o passaporte.”

Falha: O processo pressupõe que o documento disponibilizado esteja correto.

A PF orienta que o titular confira o passaporte no momento da entrega. Erros de impressão ou digitação podem exigir nova caderneta.

Justificativa: A retirada deveria possuir decisão específica sobre conformidade do documento, com retorno ao fluxo de correção quando necessário.

F29. Ausência de risco de indisponibilidade dos serviços eletrônicos anteriores ao atendimento

Tipo: FP | Gravidade: Alta

Trecho:

“F2: sistema instável em 20 e 21/01/2026.”

Falha: O relatório identifica um episódio, mas não estrutura a indisponibilidade como risco operacional nas etapas eletrônicas.

A PF possui formulário específico para reportar falhas em preenchimento, pagamento, agendamento e consulta.

Também registrou oficialmente indisponibilidade do agendamento em abril de 2024.

Justificativa: O risco atravessa múltiplas etapas e não deveria depender exclusivamente da notícia de um único episódio.

F30. Ausência do risco de pagamento a destinatário fraudulento

Tipo: FP | Gravidade: Alta

Trecho:

“Sites intermediários cobram taxa extra.”

Falha: O problema é mais amplo do que cobrança por assessoria.

A PF alerta especificamente para golpes envolvendo pagamentos encaminhados a destinatários não oficiais.

Justificativa: É necessário distinguir serviço de assessoria privada de fraude no pagamento. Esses eventos possuem mecanismos de falha e danos diferentes.

F31. Omissão do risco de indisponibilidade de vagas apesar do pagamento

Tipo: FP | Gravidade: Média

Trecho:

“F3: espera por vaga de até 30 dias.”

Falha: A análise trata apenas do tempo de espera, não da situação em que o sistema apresenta ausência de horários disponíveis.

A PF orienta o cidadão a tentar outros horários ou unidades e prevê orientação específica em determinadas circunstâncias.

Justificativa: Ausência de vaga e espera por vaga são estados operacionais diferentes, com respostas distintas.

F32. Ausência de tratamento do risco de falha na entrega biométrica

Tipo: FP | Gravidade: Alta

Trecho:

“Atendente confere biometria e entrega.”

Falha: Não existe ramo de exceção para falha do sistema ou impossibilidade justificada da conferência.

Justificativa: O art. 53 fornece contingência expressa. Um blueprint que não represente esse cenário não descreve adequadamente a operação de entrega.

E. Inferências mal sustentadas e fragilidades metodológicas
F33. Contrato com a Casa da Moeda não suficientemente verificado

Tipo: FS | Gravidade: Alta

Trecho:

“Contrato PF–Casa da Moeda (citado como nº 40/2022, 5º aditivo em ago./2026 [S], B).”

Falha: O próprio relatório reconhece que a informação contratual foi obtida de fonte secundária não aberta.

Justificativa: A identificação do contrato é central para compreender responsabilidades, prazos, pagamentos e níveis de serviço. Esses elementos não podem ser presumidos com base em resumo de buscador.

O número, a vigência e os aditivos devem permanecer classificados como não comprovados até exame do instrumento contratual.

F34. Cadeia de transmissão de dados não demonstrada

Tipo: FS | Gravidade: Alta

Trecho:

“PF → Casa da Moeda (dados) → posto (caderneta).”

Falha: A representação pressupõe uma transferência operacional de dados entre instituições, mas não identifica o mecanismo, controles ou responsáveis.

Justificativa: A relação institucional e a atividade de fabricação não comprovam, por si, o formato da integração nem as atividades intermediárias.

O próprio relatório reconhece essa lacuna, mas apresenta a passagem de bastão como componente estabelecido do blueprint.

F35. Classificação inadequada da confiança no bastidor produtivo

Tipo: FS | Gravidade: Alta

Trecho:

“FATO, A para produção e transporte; M para o conteúdo trocado.”

Falha: O relatório atribui confiança alta a um processo operacional composto, embora não demonstre suas etapas intermediárias.

Justificativa: É justificável atribuir confiança alta ao fato geral de que a Casa da Moeda produz e transporta passaportes, conforme a informação oficial. Isso não autoriza confiança equivalente para logística, controles de recebimento e transições internas não observadas.

F36. Inferência não demonstrada sobre atuação do Funapol

Tipo: FS | Gravidade: Média

Trecho:

“Conselho Gestor administra o Funapol; PF contrata e paga a Casa da Moeda.”

Falha: A linha de apoio reúne atribuições institucionais, orçamento e execução contratual sem demonstrar os procedimentos que os conectam à emissão individual.

Justificativa: A relação entre arrecadação, disponibilidade orçamentária, empenho, liquidação e pagamento contratual exige evidências específicas.

Não basta comprovar que determinada receita integra o fundo para concluir como ela financia operacionalmente cada atividade.

F37. Falta de comprovação da frequência das suspensões

Tipo: FS | Gravidade: Média

Trecho:

“2017, 2022 e 2025 (...) Recorrente.”

Falha: O relatório apresenta episódios noticiados, mas não estabelece critério operacional para classificar a frequência.

Justificativa: Três eventos históricos podem demonstrar repetição, mas não permitem determinar taxa de ocorrência, duração média ou probabilidade de nova suspensão.

A classificação deve permanecer descritiva, sem aparentar uma mensuração de confiabilidade inexistente.

F38. Ausência de referências bibliográficas recuperáveis

Tipo: FS | Gravidade: Alta

Trecho:

“S1: gov.br, Obter passaporte)”

Falha: A seção de referências não apresenta URLs completas, identificadores documentais suficientes ou registros verificáveis para várias fontes.

Justificativa: O título de uma página não basta para comprovar qual versão foi consultada.

Isso é particularmente relevante porque páginas governamentais podem ser atualizadas. Sem referência recuperável, a auditoria independente fica prejudicada.

F39. Uso excessivamente amplo da classe “FATO, A”

Tipo: FS | Gravidade: Média

Trecho:

“E5 (...) FATO, A.”

Falha: Uma classificação única é atribuída a conjuntos de afirmações que misturam regras normativas, procedimentos, estimativas e hipóteses.

Justificativa: A comprovação de uma obrigação normativa não demonstra que ela é executada uniformemente em todos os postos.

O relatório deveria diferenciar:

Processo exigido pela norma;
Processo declarado oficialmente;
Processo efetivamente observado;
Processo inferido.
F40. Declaração conclusiva excessiva sobre cobertura do blueprint

Tipo: FS | Gravidade: Alta

Trecho:

“As sete etapas têm jornada, bastidor, evidência, norma e fail point, ou a lacuna declarada.”

Falha: A checagem final utiliza a existência formal das camadas como evidência de cobertura operacional.

Justificativa: Ter uma célula preenchida ou declarar uma lacuna não comprova que a operação está suficientemente modelada.

As omissões relativas às verificações de segurança, à gestão de exceções e aos erros de fabricação demonstram que a verificação de completude foi insuficiente.

3. Problemas estruturais mais importantes

Além das falhas individualizadas, há três problemas que afetam o resultado global.

3.1 A operação foi excessivamente linearizada

O fluxo principal segue:

Solicitação → Pagamento → Agendamento → Atendimento → Produção → Entrega.

Esse encadeamento representa adequadamente a jornada nominal.

Entretanto, não representa com profundidade os caminhos de exceção necessários a um AS-IS operacional.

Entre os pontos que deveriam constituir decisões explícitas estão:

Resultado das verificações de segurança;
Possibilidade de atendimento simplificado;
Inconsistências biométricas;
Indisponibilidade de sistemas externos;
Aceitação de situações excepcionais;
Erro de ofício;
Erro de fabricação;
Impossibilidade de conferência na entrega.

Os respectivos procedimentos encontram amparo em diferentes dispositivos da IN 173/2020.

3.2 Os pontos de decisão não estão associados suficientemente aos responsáveis

O relatório identifica decisões como D1, D2, D3 e D4.

Porém, decisões operacionais relevantes são praticadas por atores diferentes: atendentes, supervisores, gestores locais, chefias e sistemas automatizados.

Um blueprint operacional precisa mostrar quem toma cada decisão, com base em qual evidência e qual resultado altera o fluxo.

Essa ausência é especialmente relevante quando a decisão produz exceções, reprocessamento ou impedimento à emissão.

3.3 O relatório não distingue adequadamente controles administrativos e evidências operacionais

A IN 173 prevê registros no SINPA, digitalização de documentos, arquivamentos, autorizações de chefia e procedimentos de contingência.

Esses elementos não devem aparecer somente na coluna de apoio tecnológico.

Eles constituem evidências da execução, instrumentos de controle e pontos de responsabilidade administrativa.

4. O que não considero falha

Para preservar o rigor da auditoria, alguns aspectos não devem ser penalizados.

1. Jornada estruturada em sete etapas.
É uma decomposição razoável da experiência do cidadão. Não existe necessidade de criar uma nova etapa para cada atividade administrativa.

2. Ausência de dados internos não públicos.
Não é erro deixar campos sem informação quando a documentação não permite verificá-los. O problema surge quando o relatório não aproveita procedimentos públicos existentes ou apresenta inferências como fatos.

3. Identificação da diferença entre prazo normativo e orientação operacional.
A divergência apontada no relatório possui fundamento. A falha está na análise incompleta de suas implicações, não na identificação do problema.

4. Reconhecimento de lacunas na produção e logística.
É epistemicamente correto não inventar procedimentos internos. O relatório deveria, entretanto, preservar essa incerteza também na matriz e nas classificações de confiança.

5. Inclusão de eventos históricos.
Falhas de anos anteriores podem ser relevantes para analisar vulnerabilidades da operação atual, desde que contextualizadas e não apresentadas automaticamente como ocorrências em curso.

5. Priorização das correções
Prioridade	Falhas	Justificativa
P0: Essencial	F8, F9, F10	Controles de segurança e contingência omitidos
P0: Essencial	F14, F15, F27, F28	Retrabalho, erro de ofício e fabricação ausentes
P0: Essencial	F33, F34, F35	Cadeia produtiva e contratual insuficientemente comprovada
P1: Alta	F3, F4, F5	Procedimentos excepcionais e modalidades confundidos
P1: Alta	F11, F12, F24, F32	Gestão de vagas e contingência biométrica incompletas
P1: Alta	F25, F26, F29, F30	Falhas digitais, financeiras e de fraude submodeladas
P1: Alta	F38, F39, F40	Problemas de auditabilidade e confiança
P2: Complementar	Demais falhas	Exceções documentais, evidências e aprofundamento normativo

A prioridade representa minha avaliação da importância de cada correção para a fidelidade do blueprint, não uma classificação oficial de risco da Polícia Federal.

6. Conclusão da auditoria

Foram identificadas 40 falhas substantivas, distribuídas entre:

Erros factuais e interpretações inadequadas;
Processos de bastidor ausentes ou insuficientes;
Evidências e normativos omitidos;
Fail points não identificados;
Fragilidades de fundamentação e rastreabilidade.

Esse total corresponde aos achados desta auditoria, não a uma garantia de exaustividade absoluta. Alguns procedimentos internos, especialmente os ligados à Casa da Moeda e à infraestrutura do SINPA, não puderam ser auditados integralmente com fontes públicas.

A conclusão central é que o relatório v1 constitui um bom mapeamento preliminar da jornada, mas ainda não um Service Blueprint AS-IS suficientemente validado da operação.

Seu problema mais importante não é a falta de detalhamento indiscriminado. É a ausência de mecanismos operacionais que determinam o comportamento do serviço quando a execução não segue o caminho esperado.

Os controles de segurança, contingências, exceções biométricas, correções de erros, responsabilidades decisórias e evidências de processamento deveriam ocupar posições explícitas no blueprint.

Fontes oficiais fundamentais para correção
Instrução Normativa DG/PF nº 173/2020. Principal referência para controles, decisões, exceções, documentos e execução operacional.
Serviço Obter Passaporte, gov.br. Referência para a jornada institucionalmente declarada.
Orientações oficiais de agendamento. Referência para disponibilidade de vagas e situações excepcionais.
Orientações oficiais sobre erros no passaporte. Referência para o tratamento de não conformidades.
Pesquisa de satisfação da Polícia Federal. Referência para os aspectos da experiência do usuário monitorados pela instituição.

Parecer final: o relatório precisa de revisão substantiva antes de ser utilizado como base confiável para diagnóstico de gargalos, avaliação de controles ou redesenho operacional do serviço.