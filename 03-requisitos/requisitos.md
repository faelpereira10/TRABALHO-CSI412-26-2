# 4. Requisitos do Software

**Base usada:** InvenTree `1.7.2` (commit `7a137c894`, tag `1.7.2`).

## Requisitos Funcionais
- **RF-1 — Cadastro de peças, revisões e listas de materiais (BOM):** O sistema deve permitir cadastrar peças em categorias, controlar revisões de um mesmo produto e montar listas de materiais (BOM) com itens opcionais e peças substitutas.
  - *Evidências:* `src/backend/InvenTree/part/models.py`, `src/frontend/src/tables/bom/BomTable.tsx`, `part/test_bom_item.py` e `docs/docs/part/`.
- **RF-2 — Controle de estoque, transferências e inventário:** O sistema deve permitir organizar itens físicos por localização, lote, número de série e validade, além de transferir estoque entre locais e registrar contagens de inventário.
  - *Evidências:* `src/backend/InvenTree/stock/models.py`, `order/models.py` (`TransferOrder`), `src/frontend/src/tables/stock/StockItemTable.tsx`, `stock/test_api.py` e `docs/docs/stock/`.
- **RF-3 — Leitura e geração de códigos de barras:** O sistema deve permitir gerar etiquetas próprias e ler códigos de barras internos ou de fornecedores (como DigiKey, LCSC e Mouser) pela câmera ou leitor, permitindo manter o histórico das leituras quando habilitado.
  - *Evidências:* `src/backend/InvenTree/plugin/builtin/barcodes/`, `plugin/builtin/suppliers/`, `src/frontend/src/components/barcodes/`, `test_inventree_barcode.py` e `docs/docs/barcodes/`. O registro depende de `BARCODE_STORE_RESULTS`.
- **RF-4 — Controle de acesso por papéis (RBAC):** O sistema deve permitir agrupar usuários e definir o que cada grupo pode visualizar, criar, editar ou excluir nos 12 papéis do sistema, além de diferenciar acessos administrativos.
  - *Evidências:* `src/backend/InvenTree/users/ruleset.py`, `users/permissions.py`, `users/tests.py` e `docs/docs/settings/`.

## Requisitos Não Funcionais
- **RNF-1 — Segurança e proteção de acesso:** O sistema deve proteger o acesso e evitar uso abusivo, permitindo limitar excesso de requisições na API, permitindo expiração de tokens e bloqueando links externos por padrão na geração de PDFs.
  - *Evidências:* `src/backend/InvenTree/InvenTree/settings.py`, `report/fetcher.py`, `SECURITY.md` e versão `1.4.0` no `CHANGELOG.md`.
- **RNF-2 — Histórico e auditoria de alterações:** O sistema deve proporcionar rastreabilidade e auditabilidade das movimentações e alterações relevantes, registrando-as e permitindo consulta conforme permissões.
  - *Evidências:* `src/backend/InvenTree/audit/models.py`, `audit/api.py`, `audit/tests.py` e versão `1.7.0` no `CHANGELOG.md`.
- **RNF-3 — Extensibilidade por plugins e testes automatizados:** O sistema deve ser extensível por plugins sem exigir alteração do núcleo e favorecer a manutenção por testes e verificações automatizadas.
  - *Evidências:* `src/backend/InvenTree/plugin/`, `.github/workflows/` (`qc_checks.yaml`, `frontend.yaml`) e `docs/docs/plugins/`.
- **RNF-4 — Suporte a múltiplos idiomas:** O sistema deve permitir usar tanto a interface quanto as mensagens do servidor em vários idiomas diferentes, com atualização e checagem das traduções.
  - *Evidências:* `src/backend/InvenTree/locale/` (40 idiomas), `src/frontend/src/locales/` (41 idiomas), `crowdin.yml` e `.github/workflows/check_translations.yaml`.

## Referências verificadas no commit de referência

| Requisito | Evidência direta |
|---|---|
| RF-1 | [Part e revisões](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/part/models.py#L1176-L1270); [BomItem](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/part/models.py#L3179-L3299); [testes de BOM](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/part/test_api.py#L3146-L3300) |
| RF-2 | [StockItem](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/stock/models.py#L1202-L1342); [transferência](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/stock/serializers.py#L2052-L2166) |
| RF-3 | [API e histórico condicional](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/plugin/base/barcodes/api.py#L40-L88); [documentação de leitura](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/docs/docs/barcodes/index.md) |
| RF-4 | [12 papéis](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/users/ruleset.py#L9-L38); [RuleSet](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/users/models.py#L430-L491) |
| RNF-1 | [throttling](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/InvenTree/settings.py#L600-L613); [expiração de tokens](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/users/models.py#L263-L266); [restrições de PDF](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/report/fetcher.py) |
| RNF-2 | [modelo de auditoria](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/audit/models.py#L322-L375); [consulta e permissões](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/audit/api.py#L169-L211) |
| RNF-3 | [plugins](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/docs/docs/plugins/); [checagens](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/.github/workflows/qc_checks.yaml); [frontend CI](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/.github/workflows/frontend.yaml) |
| RNF-4 | [locales backend](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/locale/); [locales frontend](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/frontend/src/locales/); [checagem](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/.github/workflows/check_translations.yaml) |

A árvore Git contém 40 diretórios de idioma no backend e 41 no frontend; isso não implica que todas as traduções estejam completas.
