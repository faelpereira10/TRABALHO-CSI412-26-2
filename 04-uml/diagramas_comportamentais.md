# Diagramas Comportamentais

## 1. Diagrama de Atividades — Transferência de Estoque

```mermaid
flowchart TD
    Inicio(["Início: Solicita transferência"]) --> Envia["Envia itens, quantidade e destino"]
    Envia --> ValQtd{"Quantidade > 0?"}

    ValQtd -->|"Não"| ErroQtd["Erro 400: Quantidade inválida"]
    ErroQtd --> FimErro(["Fim: Operação recusada"])

    ValQtd -->|"Sim"| ValLoc{"Destino não estrutural?"}
    ValLoc -->|"Não"| ErroLoc["Erro 400: Local estrutural"]
    ErroLoc --> FimErro

    ValLoc -->|"Sim"| ValDisp{"Item em estoque ou transferência fora de estoque permitida?"}
    ValDisp -->|"Não"| ErroDisp["Erro 400: Item indisponível"]
    ErroDisp --> FimErro

    ValDisp -->|"Sim"| DecMerge{"Mesclar lote compatível?"}

    DecMerge -->|"Sim"| Mescla["Divide se preciso e mescla lote"]
    DecMerge -->|"Não"| DecParcial{"Quantidade < saldo?"}

    DecParcial -->|"Sim"| Divide["Divide lote (splitStock)"]
    DecParcial -->|"Não"| MoveTotal["Move item inteiro (move)"]

    Mescla --> Salva["Salva no banco e registra auditoria"]
    Divide --> Salva
    MoveTotal --> Salva

    Salva --> FimOk(["Fim: Transferência concluída"])
```

 O diagrama de atividades representa a movimentação direta `StockTransfer`, não todo o ciclo de uma ordem `TransferOrder`.
