# Revisão final da documentação

Base: especificação csi412_tp.pdf, versão InvenTree 1.7.2, commit `7a137c8947e5c781d2f4a28b2ae55acbc2af054e`.

| Seção | Verificação | Resultado |
|---|---|---|
| 2 | Autorização do software | Confirmada por Rafael |
| 3.1 | Problema, público, usuários, funcionalidades, tecnologia, licença, versão, duas personas e JTBD | Documentados; principais artefatos conferidos; personas são inferências |
| 3.2 | Pelo menos três acontecimentos, práticas e três conceitos de processo | Documentados; commits e changelog conferidos; totais históricos a reproduzir |
| 4 | 4 RF, 4 RNF, 4 histórias, 8 cenários | Presentes; evidências principais conferidas; textos sincronizados com Pedro (ressalvas abaixo) |
| 5 | 5 diagramas, pelo menos 5 correspondências | 4 diagramas e 7 correspondências; diagrama de sequência retirado por decisão de Rafael; requisito de diagramas parcialmente atendido; renderização Mermaid a conferir |
| 6 | Proposta, MVP e análise de impacto | Documentados e relacionados a RF-3 e HU03, com evidências do código-fonte |
| 7 | Branch, commits, PR, evidências, revisão | Confirmados no [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1), aprovado por DuarteCPedro e integrado |
| 8 | 2 questões éticas e responsabilidade | Documentadas; modelos, API e permissões conferidos |
| 9 | ia.md | Presente e atualizado; conferir usos anteriores |
| 10 | README e estrutura | Presentes; repositório público conforme consulta anterior |
| 11–12 | Slides, apresentação de 8–10 min e entrega | Pendentes |

## Verificações realizadas

- Código: modelos de peças, BOM, estoque, pedidos, RBAC e auditoria; serializers de transferência; testes existentes; API de códigos de barras.
- Dependências: requirements.txt e package.json, versão da API 570, licença MIT, serviços Docker e diretórios de idiomas.
- Histórico: commits de 2017, 2023, 2024 e 2026; CHANGELOG.md.
- Intervenção: diff, dois commits, aprovação formal e merge.

## Conferência rápida pela dupla

No clone do InvenTree, usando o commit original e não a branch após merge:

```powershell
git rev-list --count 7a137c8947e5c781d2f4a28b2ae55acbc2af054e
git rev-list --count --no-merges 7a137c8947e5c781d2f4a28b2ae55acbc2af054e
git shortlog -sne --no-merges 7a137c8947e5c781d2f4a28b2ae55acbc2af054e
git tag --merged 7a137c8947e5c781d2f4a28b2ae55acbc2af054e
git log --no-merges --format=%ad --date=format:%Y 7a137c8947e5c781d2f4a28b2ae55acbc2af054e | Group-Object | Sort-Object Name
git diff --check 7a137c8947e5c781d2f4a28b2ae55acbc2af054e a5e9067be5cf9c0597365a4618e4117d9e68beac
git diff --stat 7a137c8947e5c781d2f4a28b2ae55acbc2af054e a5e9067be5cf9c0597365a4618e4117d9e68beac
```

As estatísticas podem divergir conforme normalização de nomes, filtro de tags e critérios de contagem; se divergirem, registrar o critério e ajustar os números. Conferir os quatro diagramas renderizados nas páginas de UML, os links das evidências e a compreensão das decisões por ambos os integrantes.

A revisão remota foi estática, não execução do software ou da suíte de testes. Não se afirma que todos os links externos, detalhes da análise ou cenários tenham sido executados ou validados por usuários. A dupla deve fazer a conferência final exigida pelo professor.

## Sincronização com a documentação da dupla

Por solicitação de Rafael, as pastas 01-discovery, 02-processo e 03-requisitos foram sincronizadas integralmente com o [commit de Pedro](https://github.com/DuarteCPedro/TRABALHO-CSI412-26-2/commit/cf80cca84af928172d471099d3ccefc58d0be8b3), preservando o conteúdo original de cada arquivo. As evidências adicionais da revisão anterior permanecem disponíveis no histórico Git: [requisitos](https://github.com/faelpereira10/TRABALHO-CSI412-26-2/blob/bdffb9fa32c9c25c30f018cfedcb112f0b698aeb/03-requisitos/requisitos.md), [histórico](https://github.com/faelpereira10/TRABALHO-CSI412-26-2/blob/bdffb9fa32c9c25c30f018cfedcb112f0b698aeb/05-evolucao/acontecimentos_relevantes.md) e [sobre o software](https://github.com/faelpereira10/TRABALHO-CSI412-26-2/blob/bdffb9fa32c9c25c30f018cfedcb112f0b698aeb/01-discovery/sobre_software.md).

Ressalvas técnicas para interpretar os cenários preservados: o histórico de códigos de barras depende de `BARCODE_STORE_RESULTS` estar habilitado; a transferência de itens fora de estoque depende de `STOCK_ALLOW_OUT_OF_STOCK_TRANSFER`. Os perfis das personas são inferidos dos artefatos, não entrevistas. Essas observações não alteram os textos escolhidos pela dupla.
