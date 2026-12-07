# Ética e responsabilidade

Seção 8 do trabalho. Versão analisada: InvenTree 1.7.2.

## 1. Segurança e controle de acesso

**Problema:** o InvenTree gerencia informações sobre estoque, produção, fornecedores e operações comerciais. Permissões inadequadas podem permitir a consulta ou modificação indevida desses dados.

**Responsabilidade do engenheiro:** verificar os controles de acesso, aplicar o princípio do menor privilégio, proteger credenciais e tratar vulnerabilidades de maneira responsável.

**Evidências:** [regras de acesso](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/users/ruleset.py), [permissões](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/users/permissions.py) e [SECURITY.md](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/SECURITY.md). Relaciona-se a RF-4 e RNF-1.

## 2. Privacidade e auditoria

**Problema:** o histórico de alterações e movimentações pode associar ações a usuários. Embora seja útil para rastreabilidade, sua exposição indevida pode afetar a privacidade dos usuários.

**Responsabilidade do engenheiro:** limitar a coleta ao necessário, restringir o acesso aos registros de auditoria e definir políticas adequadas de retenção e proteção dos dados.

**Evidências:** [modelo de auditoria](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/audit/models.py), [API de auditoria](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/audit/api.py) e [testes de auditoria](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/audit/tests.py). Relaciona-se a RNF-2 e HU04.

Discussão baseada na investigação já realizada; não representa a constatação de uma vulnerabilidade ou incidente. Revisão pela dupla pendente.
