# Diagrama AS-IS: emissão do passaporte comum pela Polícia Federal

Jornada de um adulto no primeiro passaporte, no prazo normal, em 18/12/2026. Deriva de [C_blueprint_asis.md](C_blueprint_asis.md) e usa os mesmos códigos: E = etapa, F = ponto de falha.

```mermaid
flowchart TD
  Cid([Cidadão adulto]) -->|percebe a necessidade| E0[E0 Decide viajar]
  E0 -->|consulta os sites da PF e do gov.br| E1[E1 Prepara documentos]
  E1 -->|entra com a conta| E2[E2 Preenche o formulário]
  E2 -->|recebe o protocolo| E3[E3 Paga R$ 257,25]
  E3 -->|pagamento compensado| E4[E4 Escolhe posto e horário]
  E4 -->|comparece no dia| E5[E5 Atendente confere e coleta foto e digitais]
  E5 -->|recebe a data prevista| E6[E6 Aguarda a produção]
  E6 -->|recebe e-mail de aviso| E7[E7 Atendente de entrega confere e entrega]
  E7 -->|confere os dados| Fim([Passaporte em mãos])

  subgraph BS[Backstage: Polícia Federal]
    SINPA[(SINPA)]
    Gestor[Gestor do posto]
    Cons[Consultas: STI-MAR, AFIS, bases eleitoral e militar]
    L1{{LACUNA: quem analisa o alerta e decide}}
    L2{{LACUNA: quem libera o pedido e como os dados seguem}}
    L3{{LACUNA: como o posto recebe as cadernetas}}
    L4{{LACUNA: destino do não retirado}}
  end

  subgraph PS[Processos de Suporte: terceiros]
    Gov[Login gov.br]
    Pag[PagTesouro e bancos]
    JE[Justiça Eleitoral e Serviço Militar]
    RF[Receita Federal: CPF]
    CMB[Casa da Moeda]
  end

  E1 -.->|regulariza título e alistamento| JE
  E1 -.->|regulariza CPF| RF
  E2 -.->|autentica| Gov
  Gov -.->|envia CPF e nascimento| E2
  E2 -.->|registra o pedido| SINPA
  E3 -.->|paga| Pag
  Pag -.->|informa o pagamento| SINPA
  Gestor -->|publica as vagas| SINPA
  SINPA -.->|mostra as vagas| E4
  E5 -.->|registra o atendimento| SINPA
  SINPA -->|aciona| Cons
  JE -.->|fornece as bases| Cons
  Cons -->|sem alerta| L2
  Cons -->|com alerta| L1
  L1 -->|liberado| L2
  L2 -->|dados do pedido| CMB
  CMB -->|cadernetas prontas| L3
  L3 -->|atualiza o andamento| SINPA
  SINPA -.->|avisa o cidadão| E6
  E7 -.->|registra a entrega| SINPA

  F1[/F1 CRÍTICO: falta de verba/] -->|para a produção| CMB
  F2[/F2 CRÍTICO: sistema fora do ar, E2 a E7/] -->|derruba| SINPA
  E4 -->|não encontra vaga| F3[/F3 CRÍTICO: sem vaga ou vaga distante/]
  F3 -->|tenta outro dia ou posto| E4
  E1 -->|pendência| F4[/F4 Pendência eleitoral, militar ou de CPF/]
  F4 -->|regulariza e volta| E1
  Cons -->|divergência na base| F4
  E2 -->|não autentica| F5[/F5 Não entra no gov.br/]
  E2 -->|cai em site não oficial| F6[/F6 Site intermediário cobra a mais/]
  E5 -->|documento não aceito| F7[/F7 Documento recusado/]
  F7 -->|volta a preparar| E1
  E7 -->|não retira em 90 dias| F8[/F8 Cancelado, taxa perdida/]
  F8 -->|destino não publicado| L4
  L1 -->|impedimento confirmado| Barra([Pedido barrado])

  classDef critico fill:#b91c1c,stroke:#7f1d1d,color:#ffffff
  classDef falha fill:#fde68a,stroke:#b45309,color:#1f2937
  classDef lacuna fill:#e5e7eb,stroke:#4b5563,color:#111827,stroke-dasharray:5 5
  class F1,F2,F3 critico
  class F4,F5,F6,F7,F8 falha
  class L1,L2,L3,L4 lacuna
```

**Como ler:**
- **Coluna principal (E0 a E7):** o caminho do cidadão.
- **Setas cheias:** sequência da jornada ou passagem de trabalho.
- **Setas tracejadas:** consulta ou troca de informação.
- **Vermelho:** os três pontos de falha críticos. **Amarelo:** os demais.
- **Cinza tracejado:** lacuna, ou seja, passo sem responsável identificado em fonte pública.

## Passagens entre atores

Todas as passagens têm origem e destino definidos. Em duas delas, o contrato 40/2022 entre a PF e a Casa da Moeda define quem entrega a quem, mas nenhuma fonte pública diz qual área da PF executa a tarefa. É isso que o diagrama marca como lacuna.

| De | Para | O que passa | Situação |
|---|---|---|---|
| Cidadão | Login gov.br | Conta e senha | Conhecida |
| Login gov.br | Formulário da PF | CPF e data de nascimento | Conhecida |
| PagTesouro e bancos | SINPA | Pagamento da taxa | Conhecida |
| Gestor do posto | Cidadão, pela agenda | Vagas | Conhecida |
| Atendente | SINPA | Documentos, foto e digitais | Conhecida |
| Justiça Eleitoral e Serviço Militar | PF | Situação do cidadão | Conhecida |
| PF | Casa da Moeda | Dados do pedido liberado | Prevista no contrato (integração com os sistemas da PF). **Lacuna:** qual área da PF libera o pedido e como os dados seguem |
| Casa da Moeda | Posto da PF | Cadernetas prontas | Prevista no contrato (a Casa da Moeda distribui e entrega). **Lacuna:** quem, no posto, recebe e confere |
| Atendente de entrega | Cidadão | Passaporte | Conhecida |
