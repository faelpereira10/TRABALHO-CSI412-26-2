# Uso de Inteligência Artificial

## Ferramenta utilizada

ChatGPT, com apoio da integração com o GitHub.

## Objetivo

Auxiliar na compreensão do código-fonte, na organização da investigação, na definição da proposta de evolução, na elaboração e revisão da documentação e na identificação de formas de verificar as informações levantadas.

## Principais prompts

As solicitações abaixo estão resumidas e reformuladas para representar os principais objetivos das consultas realizadas:

- Com base na especificação do trabalho e nos arquivos da investigação, quais etapas ainda precisam ser concluídas?
- Analisando o código e a documentação do InvenTree, quais oportunidades de melhoria podem ser identificadas e quais evidências sustentam essas propostas?
- Como delimitar o MVP e avaliar o impacto da evolução proposta, mantendo a compatibilidade com a versão 1.7.2?
- Quais arquivos precisam ser consultados ou alterados para corrigir as inconsistências na documentação da API de códigos de barras?
- Quais comandos Git e procedimentos de revisão permitem verificar as alterações e confirmar que a intervenção está restrita ao escopo definido?
- Como conferir a documentação acadêmica em relação aos requisitos do trabalho e às evidências disponíveis no repositório oficial?

## Resultados utilizados

- Orientações para investigar o código-fonte e localizar evidências.
- Apoio na definição da proposta de evolução, do MVP e da análise de impacto.
- Sugestões de redação, elaboração e revisão de documentos, incluindo atualizações diretas de arquivos no repositório acadêmico.
- Orientações para corrigir a documentação de códigos de barras e organizar a intervenção por branches, commits e pull request.
- Sugestões de comandos e procedimentos para verificar as informações e as alterações realizadas.
- Organização e sincronização da documentação produzida pela dupla.

## Resultados descartados ou ajustados

Foram descartadas propostas que exigiam novas funcionalidades de estoque, alterações na interface ou mudanças nas regras de negócio, por ampliarem o escopo da intervenção.

Também foi descartado o uso da branch master como referência, mantendo a versão 1.7.2 (commit `7a137c894`) como base da investigação. Sugestões de documentação foram ajustadas de acordo com o código, os documentos da dupla e os requisitos do trabalho.

## Verificação das informações

As respostas da IA foram utilizadas como apoio, e não como evidência do projeto. A partir das orientações recebidas, a dupla realizou conferências por meio do terminal, da leitura dos arquivos e da comparação com os registros do GitHub. A investigação também contou com inspeção estática auxiliada pela IA.

Entre os procedimentos de verificação estão:

- Consulta ao código-fonte e à documentação do [repositório oficial do InvenTree](https://github.com/inventree/InvenTree/tree/7a137c8947e5c781d2f4a28b2ae55acbc2af054e), utilizando a versão analisada.
- Conferência das branches, do commit de referência e do estado do repositório com comandos como `git branch -a`, `git log -1 --oneline` e `git status`.
- Consulta ao histórico Git para fundamentar a análise da evolução e das práticas de desenvolvimento.
- Comparação das alterações por meio de `git diff` e dos arquivos modificados no GitHub.
- Verificação do comportamento descrito na documentação a partir dos arquivos `api.py`, `serializers.py`, `BarcodeScanDialog.tsx` e dos testes existentes.
- Revisão da intervenção pelo outro integrante, com aprovação formal no [Pull Request #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1) e posterior integração à branch de referência.

Os comandos complementares para reprodução das estatísticas históricas e conferência do diff estão disponíveis em [revisao_final.md](../revisao_final.md). Os resultados da inspeção documental estão registrados em [testes e evidências](../06-implementacao/testes_evidencias.md).

Como a intervenção foi exclusivamente documental, a validação concentrou-se na correspondência entre a documentação, o código-fonte e o diff. Não há execução de testes funcionais confirmada.

As decisões finais, a implementação no fork e a aprovação do pull request ficaram sob responsabilidade da dupla.
