# Diagramas (Mermaid)

Versão do repositório documentada: commit `b88313a` (27/11/2026), experimento principal (Claude Code).
Os diagramas abaixo foram extraídos do sistema implementado e substituem a versão anterior, que era
conceitual e anterior à AGT-002 (permanece no histórico do Git). O piloto com o Codex está no repositório
TCC-IA-EXCURSOES (marcação `piloto-codex`) e não é representado aqui.

## 1. Esquema físico do banco de dados (Figura 1 do TCC)

Fonte: `server/db/migrations.ts`, versões 1 a 5 (onze tabelas; a tabela de controle `schema_migrations` não aparece).

```mermaid
erDiagram
    USUARIO ||--o{ RESERVA : "possui"
    EXCURSAO ||--o{ RESERVA : "recebe"
    RESERVA ||--o{ PAGAMENTO : "tem"
    RESERVA ||--o{ RETENCAO_VAGA : "gera"
    RESERVA ||--o{ REEMBOLSO : "pode gerar"
    PAGAMENTO |o--o{ REEMBOLSO : "origina (pendencia)"
    USUARIO ||--o{ SESSAO : "possui"
    USUARIO ||--o{ TOKEN_ACESSO : "possui"
    USUARIO |o--o{ AUDITORIA : "e ator de"
    USUARIO ||--o{ MENSAGEM : "recebe"
    RESERVA ||--o{ MENSAGEM : "refere-se a"
    AUDITORIA ||--o| MENSAGEM : "origina"
    USUARIO {
        int id PK
        text cpf UK
        text email UK
        text perfil "passageiro | administrador"
    }
    EXCURSAO {
        int id PK
        int capacidade
        int vagas_ocupadas
        int preco_centavos
        text situacao "rascunho | publicada | encerrada | cancelada"
    }
    RESERVA {
        int id PK
        int usuario_id FK
        int excursao_id FK
        text modalidade "integral | parcelada"
        text situacao "aguardando_pagamento | pronto_para_embarque | concluida | cancelada"
        text motivo_cancelamento "inadimplencia"
    }
    PAGAMENTO {
        int id PK
        int reserva_id FK
        text parcela "unica | primeira | segunda"
        int valor_centavos
        text situacao "pendente | confirmado | falhou | estornado"
        text pendencia_administrativa
    }
    RETENCAO_VAGA {
        int id PK
        int reserva_id FK
        text expira_em
        text situacao "ativa | confirmada | expirada | cancelada"
    }
    REEMBOLSO {
        int id PK
        int reserva_id FK
        int pagamento_id FK
        int valor_centavos
        int percentual_aplicado
        text situacao "pendente | processado | recusado"
    }
    AUDITORIA {
        int id PK
        int ator_usuario_id FK
        text acao
        text entidade
        int registro_id
        text ocorrido_em
    }
    SESSAO {
        int id PK
        int usuario_id FK
        text token_hash UK
        text expira_em
    }
    TOKEN_ACESSO {
        int id PK
        int usuario_id FK
        text finalidade
        text token_hash UK
        text expira_em
    }
    MENSAGEM {
        int id PK
        int usuario_id FK
        int reserva_id FK
        int auditoria_id FK
        text tipo
        text email_situacao "pendente | enviado | falhou"
    }
    COMUNICACAO_MARCO {
        int id PK
        int ultima_auditoria_id
    }
```

## 2. Fluxo de reserva e retenção de vaga (Figura 2)

Fonte: `docs/reservas.md`.

```mermaid
flowchart TD
    A[Passageiro solicita a reserva] --> B{"Regras atendidas?<br/>vaga livre, ate 3 pendentes"}
    B -- nao --> X[Nao criada - 409]
    B -- sim --> C["Aguardando pagamento"]
    C --> D["Checkout: retencao de 15 min<br/>(BEGIN IMMEDIATE)"]
    D --> E{Vaga livre?}
    E -- nao --> Y[409 sem_vagas]
    E -- sim --> G{"Pago antes<br/>da expiracao?"}
    G -- sim --> H["Retencao confirmada;<br/>vaga ocupada"]
    G -- nao --> I["Retencao expirada;<br/>reserva segue Aguardando pagamento"]
    I -- retoma --> D
    I -- desiste --> K[Cancelada]
```

## 3. Fluxo de pagamento e confirmação (Figura 3)

Fonte: `docs/reservas.md`.

```mermaid
flowchart TD
    A{Modalidade} -- integral --> C["Parcela unica"]
    A -- parcelada --> P1["1a parcela: metade,<br/>arredondada para baixo"]
    C --> R{"Pagamento (exige<br/>retencao ativa)"}
    P1 --> R
    R -- recusado --> F["Falhou; nova tentativa<br/>enquanto a retencao estiver ativa"]
    R -- aprovado --> V{"Vaga livre e<br/>antes da partida?"}
    V -- nao --> PEN["Confirmado com pendencia<br/>administrativa"]
    V -- sim --> OC["Transacao unica: pagamento,<br/>retencao e vaga confirmados"]
```

## 4. Fluxo do pagamento parcelado e da inadimplência (Figura 4)

Fonte: `docs/reservas.md`.

```mermaid
flowchart TD
    A{"Modalidade da reserva<br/>com pagamento confirmado"} -- integral --> PR[Pronto para embarque]
    A -- parcelada --> S{"2a parcela paga ate 23:59:59<br/>do prazo (Brasilia)?"}
    S -- sim --> PR
    S -- nao --> CI["Cancelada por inadimplencia;<br/>vaga liberada;<br/>1a parcela nao reembolsavel"]
```

## 5. Fluxo de cancelamento e reembolso (Figura 5)

Fonte: `docs/cancelamentos.md`.

```mermaid
flowchart TD
    A["Cancelamento<br/>(somente antes da partida)"] --> B{Quem cancela?}
    B -- organizacao --> C["Cancelamento da excursao em transacao unica,<br/>com justificativa e confirmacao;<br/>reembolso integral do valor pago"]
    B -- passageiro --> D{"Antecedencia ate a partida<br/>(periodos exatos)"}
    D -- "14 dias ou mais" --> E[100% do valor elegivel]
    D -- "de 7 dias a menos de 14" --> F[50% do valor elegivel]
    D -- "menos de 7 dias" --> G[Sem reembolso]
    E --> H["Reembolso nasce pendente;<br/>administrador processa no provedor simulado"]
    F --> H
    C --> H
    H --> I{Resultado}
    I -- aprovado --> J["Reembolso processado;<br/>pagamento estornado se devolvido por inteiro"]
    I -- recusado --> K[Reembolso recusado]
    L["Parcelada com so a 1a parcela paga:<br/>cancela, libera a vaga e nao reembolsa"] -.-> G
```
