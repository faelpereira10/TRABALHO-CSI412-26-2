# Implementação experimental

Seção 7 do trabalho — InvenTree 1.7.2.

## Intervenção realizada

Foi atualizado o arquivo `docs/docs/barcodes/custom.md`, corrigindo a referência ao endpoint de leitura de códigos de barras, incluindo um exemplo de requisição POST autenticada e esclarecendo o fluxo de seleção de plugins. Nenhum arquivo de código executável ou banco de dados foi alterado.

- [Proposta](../05-evolucao/proposta_evolucao.md), [MVP](../05-evolucao/mvp.md) e [análise de impacto](../05-evolucao/analise_impacto.md).
- [Fork](https://github.com/faelpereira10/InvenTree-COPY-)
- [Branch de referência](https://github.com/faelpereira10/InvenTree-COPY-/tree/baseline-1.7.2): commit `7a137c8947e5c781d2f4a28b2ae55acbc2af054e`.
- [Branch de trabalho](https://github.com/faelpereira10/InvenTree-COPY-/tree/docs/barcode-improvement).
- [Pull request #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1): aprovado e integrado à branch `baseline-1.7.2`.
- [Diff completo](https://github.com/faelpereira10/InvenTree-COPY-/pull/1/files): 1 arquivo alterado, 41 linhas adicionadas e 3 removidas.

## Commits da intervenção

| Commit | Alteração |
|---|---|
| [e6ba01e](https://github.com/faelpereira10/InvenTree-COPY-/commit/e6ba01ea7318dd7ff11f851fdeddb6d6e490d3e9) | docs: fix barcode API endpoint and add request example |
| [78d45b4](https://github.com/faelpereira10/InvenTree-COPY-/commit/78d45b412ba2a27886bf31bee28b93566ad8a511) | docs: clarify barcode plugin scanning behavior |

## Verificação

Consultar [testes e evidências](testes_evidencias.md). A inspeção documental confirma que a alteração está restrita ao arquivo previsto e que o exemplo e a descrição correspondem aos artefatos analisados. Não foram executados testes funcionais pela IA.

## Andamento

- [x] Branches preparadas.
- [x] Alteração documental publicada.
- [x] Inspeção do diff e registro das evidências.
- [x] Dois commits e pull request.
- [x] Revisão formal pelo outro integrante.


- [x] Merge concluído.

## Revisão e integração

Pedro Coelho (`DuarteCPedro`) registrou uma revisão com estado **APPROVED** em 06/12/2026 às 22:10:42 (horário de Brasília). O PR foi integrado em 06/12/2026 às 22:11:20, conforme os registros do GitHub.

- [Aprovação e histórico do PR](https://github.com/faelpereira10/InvenTree-COPY-/pull/1)
- [Commit de merge — a5e9067](https://github.com/faelpereira10/InvenTree-COPY-/commit/a5e9067be5cf9c0597365a4618e4117d9e68beac)

A intervenção experimental está concluída. A aprovação refere-se à alteração documental; não comprova execução de testes funcionais.
