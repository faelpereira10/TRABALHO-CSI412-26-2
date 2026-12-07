# 6.2 — Produto Mínimo Viável (MVP)

## Escopo

Atualizar `docs/docs/barcodes/custom.md` na versão 1.7.2 para:

- Corrigir o endpoint de leitura.
- Descrever a seleção dos plugins de acordo com o código.
- Acrescentar exemplo de requisição POST com corpo JSON e autenticação.
- Verificar a alteração por inspeção do código e revisão da dupla.

## Valor entregue

Documentação mais precisa para integração e desenvolvimento de plugins.

## Fora do escopo

Novos endpoints, mudanças de regras de negócio, banco de dados, frontend, arquitetura e implementação de novos plugins.

## Justificativa

A intervenção trata uma inconsistência observada com impacto técnico reduzido. A especificação da disciplina permite uma melhoria de documentação técnica como implementação experimental.

## Critérios de aceitação

- A rota documentada deve corresponder à rota implementada.
- A descrição deve distinguir resultados vazios, resultados com erro, resultados bem-sucedidos e propagação de PermissionDenied.
- O exemplo deve apresentar método, endpoint, autenticação e corpo compatíveis com a API.
- O diff deve se limitar à documentação prevista.
- A verificação e a revisão do outro integrante devem ser registradas no GitHub.

Status: alteração publicada no [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1). Critérios técnicos conferidos por inspeção estática; revisão formal registrada por Pedro Coelho, seguida de merge na branch baseline-1.7.2. Consultar [evidências](../06-implementacao/testes_evidencias.md).
