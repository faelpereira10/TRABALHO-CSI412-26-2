# Software Archaeology — InvenTree

Trabalho prático de Engenharia de Software I (CSI412) — UFOP/ICEA — 2026/2.

Professor: Igor Muzetti Pereira.

## Integrantes

- Rafael Pereira da Silveira
- Pedro Coelho

## Software analisado

InvenTree, sistema livre de gestão de estoque e componentes.

- [Projeto original](https://github.com/inventree/InvenTree)
- [Versão analisada: 1.7.2](https://github.com/faelpereira10/InvenTree-COPY-/blob/7a137c8947e5c781d2f4a28b2ae55acbc2af054e/src/backend/InvenTree/InvenTree/version.py)
- Commit de referência: `7a137c8947e5c781d2f4a28b2ae55acbc2af054e`.
- [Fork para intervenção experimental](https://github.com/faelpereira10/InvenTree-COPY-)
- [Branch de referência](https://github.com/faelpereira10/InvenTree-COPY-/tree/baseline-1.7.2)
- [Branch de implementação](https://github.com/faelpereira10/InvenTree-COPY-/tree/docs/barcode-improvement)

## Objetivo

Investigar o funcionamento, os usuários, os requisitos, a arquitetura e o histórico de desenvolvimento do InvenTree, relacionando as evidências do projeto aos conceitos estudados na disciplina e propondo uma pequena evolução.

## Evolução proposta

Melhorar a documentação técnica da integração de códigos de barras, corrigindo a referência ao endpoint da API, esclarecendo a seleção dos plugins e acrescentando um exemplo de requisição. A intervenção é documental e não exige alterações nas regras de negócio ou no banco de dados.

## Organização e andamento

| Seção | Conteúdo | Situação |
|---|---|---|
| [01-discovery](01-discovery/README.md) | Software, personas e JTBD | Publicado; revisão técnica registrada |
| [02-processo](02-processo/README.md) | Histórico e processo de desenvolvimento | Publicado; revisão técnica registrada |
| [03-requisitos](03-requisitos/README.md) | Requisitos, histórias e cenários | Publicado; revisão técnica registrada |
| [04-uml](04-uml/README.md) | Diagramas e correspondências com o código | Publicado; revisão técnica registrada |
| [05-evolucao](05-evolucao/README.md) | Histórico, proposta, MVP e análise de impacto | Publicado; revisão técnica registrada |
| [06-implementacao](06-implementacao/README.md) | Alteração, verificações, commits, PR e revisão | Concluído: intervenção revisada e integrada |
| [07-etica](07-etica/README.md) | Questões éticas e responsabilidade | Redigido; evidências conferidas |
| [08-ia](08-ia/ia.md) | Registro do uso de IA | Registrado; conferência final pela dupla |
| Apresentação | Slides e roteiro | Pendente |

## Instruções para consultar a intervenção

A alteração foi realizada no fork, na branch `docs/barcode-improvement`, comparada à branch `baseline-1.7.2`. O arquivo alterado é `docs/docs/barcodes/custom.md`. Consulte o [pull request #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1) e as [evidências da implementação](06-implementacao/README.md). O PR foi aprovado por Pedro Coelho (DuarteCPedro) e integrado à branch `baseline-1.7.2`. Consulte o [commit de merge](https://github.com/faelpereira10/InvenTree-COPY-/commit/a5e9067be5cf9c0597365a4618e4117d9e68beac).

Não é necessário executar o servidor para consultar a alteração documental. A validação documental por inspeção estática está registrada na seção 7. Não há execução de testes funcionais confirmada.

## Evidências

As conclusões devem ser sustentadas por artefatos reais do projeto. Os textos auxiliados por IA serão revisados pela dupla; a IA não é fonte de evidência.

**Escolha do software:** autorizada pelo professor, conforme confirmação de Rafael. A revisão técnica documental está registrada em [revisão final](revisao_final.md). Restam a conferência da dupla, a apresentação e a entrega.

A análise original da dupla foi preservada a partir do [repositório de origem da documentação](https://github.com/DuarteCPedro/TRABALHO-CSI412-26-2), em conformidade com o relatório `arquivos_organizados.pdf`. A publicação não substitui a revisão das evidências pela dupla.
