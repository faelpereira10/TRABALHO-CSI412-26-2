# Testes e evidências da intervenção

## Método

Inspeção estática do diff do [pull request #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1/files) em comparação com o código e documentação da versão 1.7.2. Como a intervenção é exclusivamente documental, os critérios avaliados concentram-se na consistência das informações, sem alterar comportamento executável.

| Verificação | Evidência | Resultado da inspeção |
|---|---|---|
| Endpoint consistente | [custom.md original](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/docs/docs/barcodes/custom.md#L13-L19), [rotas](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/api.py#L897-L925) e [frontend](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/frontend/src/components/barcodes/BarcodeScanDialog.tsx#L127-L139) | Referência divergente removida; POST /api/barcode/ documentado |
| Corpo JSON | [BarcodeSerializer](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/serializers.py#L42-L53) e [testes existentes](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/test_barcode.py#L162-L185) | Campo barcode e exemplo de valor compatíveis |
| Autenticação | [Documentação da API](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/docs/docs/api/index.md#L94-L124) | Cabeçalho Authorization: Token documentado |
| Seleção dos plugins | [scan_barcode()](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/api.py#L143-L188) | Resultados vazios são ignorados; erros não encerram necessariamente a busca; primeiro resultado não vazio sem error encerra a busca; PermissionDenied é propagada |
| Escopo da alteração | [Diff do PR](https://github.com/faelpereira10/InvenTree-COPY-/pull/1/files) | Apenas docs/docs/barcodes/custom.md alterado |
| Formatação | [Arquivo atualizado](https://github.com/faelpereira10/InvenTree-COPY-/blob/78d45b412ba2a27886bf31bee28b93566ad8a511/docs/docs/barcodes/custom.md) | Bloco HTTP, listas e links presentes no diff; compilação da documentação não verificada |

## Antes e depois

- [Antes](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/docs/docs/barcodes/custom.md): dois caminhos divergentes e descrição imprecisa da interrupção da busca por plugins.
- [Depois](https://github.com/faelpereira10/InvenTree-COPY-/blob/78d45b412ba2a27886bf31bee28b93566ad8a511/docs/docs/barcodes/custom.md): endpoint unificado, exemplo autenticado e regras de seleção descritas.
- [Comparação visual no GitHub](https://github.com/faelpereira10/InvenTree-COPY-/pull/1/files).

## Limitações

O exemplo de requisição é ilustrativo e depende de token, permissões e item válidos. Os testes existentes foram consultados como evidência de contrato, não executados. Não foi confirmada execução de CI nem renderização pelo gerador de documentação. A inspeção foi auxiliada por IA; a revisão formal da intervenção foi registrada por Pedro Coelho no [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1), posteriormente integrado.

## Resultado final

O GitHub confirma a aprovação de `DuarteCPedro` e o [merge](https://github.com/faelpereira10/InvenTree-COPY-/commit/a5e9067be5cf9c0597365a4618e4117d9e68beac) na branch `baseline-1.7.2`. Não há execução de testes funcionais confirmada.
