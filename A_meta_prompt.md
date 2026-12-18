# Meta-prompt: pesquisa para o Service Blueprint AS-IS da emissão de passaporte pela PF

**Serviço:** emissão do passaporte comum para brasileiro.
**Canal:** híbrido, com solicitação e pagamento pela internet (gov.br e site da PF) e atendimento presencial em posto da PF.
**Órgão:** Polícia Federal (Ministério da Justiça e Segurança Pública).

## Prompt

Cole o bloco abaixo no assistente com Deep Research.

```text
# PAPEL
Atue como analista sênior de desenho de serviços públicos, especialista em
Service Blueprint (Shostack; Bitner et al.) e no serviço de passaporte da
Polícia Federal. Exija evidência como um auditor do TCU.

# SERVIÇO
- O que é: emissão do passaporte comum para brasileiro.
- Canal: solicitação, pagamento e agendamento pela internet; coleta de dados e
  retirada presenciais em posto da PF.
- Órgão responsável: Polícia Federal.
- Persona principal: adulto, no Brasil, que pede o passaporte (primeiro ou
  renovação) em prazo normal, sem urgência.
- Variações a registrar sem detalhar a jornada inteira: menor de idade, pessoa
  idosa ou com deficiência, pessoa sem internet, urgência ou emergência, perda
  ou extravio do passaporte anterior.
- Fora do escopo: passaporte diplomático e oficial, e emissão no exterior.
- Início da jornada: o cidadão descobre que precisa de passaporte.
- Fim da jornada: passaporte válido em mãos.
- Retrato AS-IS: situação vigente em dezembro de 2026. NÃO proponha melhorias,
  soluções nem estado futuro.

# OBJETIVO
Produzir uma pesquisa estruturada que sustente um Service Blueprint AS-IS. Cada
caixa do blueprint precisa ter fonte ou estar marcada como não verificada.

# PISTAS INICIAIS (verifique cada uma: confirme, corrija ou descarte)
1. Fluxo: formulário eletrônico, pagamento da GRU, agendamento, atendimento
   presencial com conferência de documentos e biometria, produção e retirada.
2. A taxa do passaporte comum seria R$ 257,25, com valores maiores para
   urgência e para perda ou extravio.
3. O Decreto 5.978/2006, alterado pelo Decreto 8.374/2014, aprova o regulamento
   dos documentos de viagem.
4. A IN 173/2020 da PF é citada em página oficial; confirme se está vigente.
5. A caderneta é produzida pela Casa da Moeda do Brasil.
6. Só o titular retira o passaporte, e há prazo de 90 dias para a retirada, sob
   pena de cancelamento.
7. O prazo de entrega citado fora de fontes oficiais é de 6 a 10 dias úteis.
8. Há notícias de suspensão da emissão por falta de orçamento e por
   instabilidade de sistema (esta em janeiro de 2026). Date cada episódio.

# BLOCOS DA PESQUISA

## (a) Etapas da jornada na ótica do cidadão
Liste as etapas em ordem, incluindo antes do formulário, desvios, retornos e
desistências. Para cada etapa: ID (E1, E2...), nome, ação do cidadão em
linguagem do cidadão, o que ele precisa ter em mãos, canal, custo, tempo ou
espera (se houver dado), pontos de decisão e caminhos alternativos.

## (b) Processos de bastidor
Para cada etapa, separe:
- linha de frente: quem ou o que interage com o cidadão (site, atendente);
- bastidor: quem faz o quê fora da vista (área ou papel, ação, prazo);
- processos de apoio: sistemas, bases consultadas, contratos e fornecedores;
- passagens de bastão entre PF, Casa da Moeda, banco arrecadador, Justiça
  Eleitoral, órgãos militares, órgãos de identificação e outros que você
  confirmar, com o dado ou objeto que trafega e o sentido.
Escreva cada processo como "ator + verbo + objeto".

## (c) Evidências físicas
Para cada etapa, o que o cidadão pode ver, ouvir, tocar ou guardar: páginas e
telas, formulário, protocolo, GRU, comprovante de pagamento, confirmação de
agendamento, e-mail, documentos exigidos, posto, senha, sinalização, guichê,
equipamentos de coleta, consulta de andamento, caderneta. Se a etapa não deixa
evidência nenhuma, registre a ausência.

## (d) Normativos aplicáveis
Pesquise leis, decretos, instruções normativas e portarias da PF e do MJSP.
Considere ao menos: Decreto 5.978/2006, Lei 13.460/2017, Lei 14.129/2021, Lei
13.709/2018 (LGPD), Lei 13.146/2015, Lei 10.048/2000 e as normas sobre a taxa,
o fundo que a recebe e a autorização de viagem de menor. Para cada norma:
dispositivo exato, o que obriga, a quem, em qual etapa, se está vigente e link
oficial. Diga quando a aplicação ao caso for interpretação sua.

## (e) Fail points conhecidos
Procure em auditorias do TCU e da CGU, ouvidorias, decisões judiciais, estudos,
imprensa e Reclame Aqui. Para cada falha: ID (F1, F2...), etapa, linha do
blueprint onde nasce, o que falha, causa provável, efeito no cidadão,
frequência ou volume (se houver), data do episódio, tipo de evidência
(auditoria | dado oficial | decisão judicial | academia | imprensa | relato de
usuário) e fonte. Separe falha recorrente de episódio isolado. Relato
individual não prova frequência. Marque à parte os pontos de espera (W) e de
decisão (D). Inclua sites falsos e intermediários que cobram pelo serviço, se
houver evidência.

# ESTRATÉGIA DE BUSCA
- Fontes primárias primeiro: gov.br/pf, servicos.pf.gov.br, gov.br/pt-br/servicos,
  planalto.gov.br, Diário Oficial da União, portal.tcu.gov.br, cgu.gov.br,
  casadamoeda.gov.br, PNCP, Fala.BR.
- Depois: repositórios da ENAP, Catálogo CAPES, SciELO, jurisprudência dos TRFs,
  imprensa e Reclame Aqui (só como sinal de falha, nunca como norma).
- Para taxa, prazo e documentos, não aceite blog ou agência de viagem como
  única fonte.

# REGRAS DE RIGOR (OBRIGATÓRIAS)
- Não invente etapas, telas, prazos, sistemas, números ou normas.
- Toda afirmação factual tem link. Sem fonte: [NÃO VERIFICADO].
- Classifique cada item: FATO | INFERÊNCIA | HIPÓTESE, com confiança A, M ou B.
- O que só pode ser descoberto observando o serviço (telas reais, filas, tempos
  no posto) recebe a marca [VERIFICAR EM CAMPO].
- Quando as fontes divergirem, mostre as duas versões e as datas.

# FORMATO DA ENTREGA
1. Resumo executivo (até meia página): jornada, os 5 fail points mais críticos e
   as maiores lacunas.
2. Tabela da jornada (bloco a).
3. Tabela de bastidores (bloco b).
4. Tabela de evidências físicas (bloco c).
5. Tabela de normativos (bloco d).
6. Tabela de fail points (bloco e).
7. Matriz do blueprint: uma coluna por etapa (E1...En) e as linhas, nesta ordem:
   evidências físicas | ações do cidadão | --- linha de interação --- | linha de
   frente | --- linha de visibilidade --- | bastidor | --- linha de interação
   interna --- | processos de apoio | normativos | fail points. Use os mesmos IDs
   das tabelas 2 a 6.
8. Diagrama mermaid do fluxo, com os fail points marcados.
9. Lacunas e plano de verificação em campo: roteiro de observação no site e no
   posto, perguntas para pedido via LAI e para entrevistar usuários.
10. Referências com link e data de acesso.

# CHECAGEM FINAL (faça antes de entregar)
- Toda etapa tem as cinco camadas (a-e) preenchidas ou a lacuna declarada?
- Algum processo de bastidor ficou sem responsável?
- Alguma proposta de melhoria entrou? Se sim, retire.
- Alguma notícia antiga foi tratada como situação atual? Se sim, date e corrija.

# INTERAÇÃO
Se algo for ambíguo, faça no máximo 2 perguntas antes de começar. Depois siga.
```

## Origem das pistas

Vieram de uma busca rápida em 04/12/2026, lida só pelos resumos dos resultados. Nenhuma página foi aberta e conferida.

| Pista | Fonte |
|---|---|
| 1, 2, 7 | [Serviço no gov.br](https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro); valores e prazo vieram sobretudo de [guias e imprensa](https://olhardigital.com.br/2026/05/05/curiosidades/quanto-custa-renovar-o-passaporte-em-2026/) |
| 3 | [Decreto 5.978/2006](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/Decreto/D5978.htm); [Decreto 8.374/2014](https://planalto.gov.br/ccivil_03/_Ato2011-2014/2014/Decreto/D8374.htm) |
| 4 | [PF, reconhecimento de firma](https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/documentacao/documentacao-reconhecimento-de-firma-em) |
| 5, 8 | [Gazeta Digital](https://www.gazetadigital.com.br/editorias/brasil/emissao-de-passaportes-e-suspensa-em-todo-o-brasil-saiba-mais-detalhes/827622) (data não identificada); [Correio Braziliense, jan./2026](https://www.correiobraziliense.com.br/brasil/2026/01/7337594-apos-dois-dias-fora-do-ar-emissao-de-passaportes-na-pf-e-normalizada.html) |
| 6 | [PF, quem pode buscar](https://www.gov.br/pf/pt-br/assuntos/passaporte/ajuda/duvidas_/entrega/entrega-quem-pode-buscar-o); [serviço no gov.br](https://www.gov.br/pt-br/servicos/obter-passaporte-comum-para-brasileiro) |
