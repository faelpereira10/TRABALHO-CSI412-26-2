# 6.1 — Proposta de evolução

## Problema e usuários afetados

Na versão 1.7.2, a documentação de códigos de barras apresenta referências divergentes ao endpoint de leitura e descreve de maneira imprecisa a interrupção da busca entre plugins. Isso pode dificultar integrações e a manutenção por desenvolvedores de plugins e integradores.

## Evidências

- [custom.md, linhas 13–28](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/docs/docs/barcodes/custom.md#L13-L28): menciona tanto `/api/barcode/` quanto `/barcode/scan/`.
- [api.py, linhas 154–188](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/api.py#L154-L188): a busca ignora resultados vazios, registra resultados de erro e continua procurando; interrompe-se no primeiro resultado não vazio sem a chave `error`. Uma exceção PermissionDenied é propagada.
- [api.py, linhas 897–925](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/api.py#L897-L925): registra a rota de leitura no caminho vazio do conjunto de rotas de códigos de barras.
- [BarcodeScanDialog.tsx](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/frontend/src/components/barcodes/BarcodeScanDialog.tsx): utiliza uma requisição POST para a leitura.
- [test_barcode.py](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/test_barcode.py): testes existentes de leitura válida e inválida.

## Solução proposta

Corrigir a referência para `POST /api/barcode/`, esclarecer as condições de continuidade e interrupção da busca entre plugins e acrescentar exemplo de requisição JSON autenticada. A melhoria será realizada no arquivo `docs/docs/barcodes/custom.md` do fork.

## Benefício esperado e prioridade

Reduzir dúvidas e possíveis erros de integração, melhorando a precisão da documentação. Prioridade média, pelo baixo esforço e benefício esperado. Não há medição de incidentes de usuários; a oportunidade decorre da inconsistência observada nos artefatos.

## Relação com a investigação

A proposta se relaciona ao [RF-3](../03-requisitos/requisitos.md), à [HU03](../03-requisitos/historias_usuario.md) e ao [diagrama de sequência](../04-uml/diagramas_comportamentais.md). A intervenção foi implementada e aprovada no [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1).
