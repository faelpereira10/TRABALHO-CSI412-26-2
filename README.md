# Software Archaeology — InvenTree

Trabalho prático de Engenharia de Software I (CSI412) — UFOP/ICEA — 2026/2.

Professor: Igor Muzetti Pereira.

## Integrantes

- Rafael Pereira da Silveira
- Segundo integrante: nome a confirmar pela dupla.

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
| 01-discovery | Software, personas e JTBD | A publicar e revisar |
| 02-processo | Histórico e processo de desenvolvimento | A publicar e revisar |
| 03-requisitos | Requisitos, histórias e cenários | A publicar e revisar |
| 04-uml | Diagramas e correspondências com o código | A publicar e revisar |
| 05-evolucao | Proposta, MVP e análise de impacto | Em elaboração |
| 06-implementacao | Alteração, verificações, commits, PR e revisão | Pendente |
| 07-etica | Questões éticas e responsabilidade | Pendente |
| 08-ia | Registro do uso de IA | Em elaboração |
| Apresentação | Slides e roteiro | Pendente |

## Instruções para consultar a intervenção

A alteração será realizada no fork, na branch `docs/barcode-improvement`, comparada à branch `baseline-1.7.2`. O arquivo alvo é `docs/docs/barcodes/custom.md`. Os links para o diff, commits, pull request e revisão serão registrados após sua realização.

Não é necessário executar o servidor para consultar a alteração documental. A validação será registrada separadamente, distinguindo inspeção estática de testes efetivamente executados.

## Evidências

As conclusões devem ser sustentadas por artefatos reais do projeto. Os textos auxiliados por IA serão revisados pela dupla; a IA não é fonte de evidência.

Status: documentação em construção. A validação da escolha do software pelo professor e os dados completos da dupla ainda precisam ser confirmados.
