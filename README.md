# Processo Oferta Pública
Definição de um processo para tramitação e publicação de ofertas públicas tecnológicas

# 10. FLUXOGRAMA BPMN

O fluxograma abaixo representa, em notação simplificada baseada em BPMN, o fluxo interno desde a submissão da tecnologia até a publicação da oferta tecnológica.

```mermaid
flowchart LR
    Start((Início)) --> A[Inventor submete demanda ao NIT]
    A --> B[NIT autua processo e confere documentação]
    B --> C{Documentação mínima completa?}
    C -- Não --> C1[Solicitar complementação ao inventor]
    C1 --> B
    C -- Sim --> D[Triagem preliminar e análise de elegibilidade]
    D --> E{Tecnologia elegível?}
    E -- Não --> E1[Arquivar, redirecionar ou recomendar proteção prévia]
    E1 --> End1((Fim))
    E -- Sim --> F[Análise técnica, mercadológica e estratégica]
    F --> G[Valoração da tecnologia]
    G --> H[Definição da modalidade de oferta e modelagem jurídica]
    H --> I[Elaboração do edital e anexos]
    I --> J[Validação técnica pelos inventores]
    J --> K[Validação jurídica e conformidade institucional]
    K --> L{Jurídico aprova?}
    L -- Não --> L1[NIT ajusta minuta conforme recomendações]
    L1 --> K
    L -- Sim --> M[Aprovação pela autoridade competente]
    M --> N{Autoridade aprova publicação?}
    N -- Não --> N1[Revisar estratégia, edital ou instrução processual]
    N1 --> H
    N -- Sim --> O[Assinar e publicar edital]
    O --> P[Ativar canal de recebimento de manifestações]
    P --> Q[Preparar análise e habilitação de interessados]
    Q --> End2((Fim da etapa coberta pelo POP))
```
