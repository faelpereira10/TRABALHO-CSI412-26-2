# Registro de uso de inteligência artificial

## Ferramenta

ChatGPT, com acesso de leitura ao código via GitHub e apoio à criação da documentação acadêmica.

## Objetivo

Auxiliar na organização do trabalho, compreensão do código, seleção de uma intervenção de baixo esforço e redação da documentação.

## Principais prompts

- "De acordo com os arquivos e a especificação do trabalho me ajude a definir quais os próximos tópicos para seguir planejando e entregar o trabalho por inteiro"
- "de acordo com oq vc consegue observar faça a analise de como podemos finalizar esse trabalho da forma mais simples e rápida possível"
- "Vamos seguir o escopo que vc definiu qual o primeiro passo para conseguir finalizar o projeto"
- "vamos criar cada arquivo do 0 nele ai conseguimos acompanhar a evolução da documentação e do código simultaneamente"

## Resultados utilizados

Planejamento, identificação da divergência de versões, proposta de melhoria documental, MVP, análise de impacto e organização inicial do repositório.

## Resultados descartados ou ajustados

As alternativas de criar funcionalidades de estoque, alterar mensagens da interface e modificar regras de negócio não foram escolhidas por ampliarem o escopo. A branch master (1.8.0 dev) não foi adotada como linha de base, para preservar a versão 1.7.2 analisada.

## Verificação

A IA consultou arquivos reais do fork no commit de referência, especialmente version.py, custom.md, api.py, BarcodeScanDialog.tsx e test_barcode.py. Rafael apresentou a saída do terminal confirmando as branches e o commit de referência. A dupla deve conferir as afirmações e referências da investigação. A revisão humana da intervenção foi posteriormente confirmada no GitHub.

Não foram executados testes do software pela IA. Este registro deverá ser atualizado conforme o trabalho evoluir.

## Restauração da documentação existente

**Prompt:** "cria todos os arquivos com suas devidas informações sem criar muita ideias apenas oq se pede a descrição do trabalho e seguindo ao máximo possível a analise ja feita enviada no arquivo arquivos_organizados".

**Resultado utilizado:** restauração dos arquivos originais da dupla a partir do repositório de Pedro Coelho, preservando os textos e diagramas Mermaid, organização das oito pastas e redação dos índices e de duas questões éticas fundamentadas na análise existente.

**Verificação:** comparação com a estrutura e o conteúdo do relatório `arquivos_organizados.pdf` e com os arquivos do repositório original. Os documentos preservados não foram revalidados integralmente no código nesta etapa. A dupla deverá revisar as evidências e completar o registro de usos anteriores de IA que não estejam neste histórico.

## Implementação experimental e verificação

**Prompt:** "oq devo corrigir no arquivo faça o passo a passo completo mas sem muita explicação". O usuário apresentou em seguida o link do [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1).

**Resultado utilizado:** instruções para alterar o arquivo custom.md, exemplo HTTP e descrição da lógica de seleção dos plugins, além de comandos Git e organização das evidências.

**Verificação:** Rafael publicou as alterações em dois commits. A IA consultou o diff real, o serializer, o código da API, a documentação de autenticação e os testes existentes. A comparação confirmou o escopo documental. Não foram executados testes funcionais; na consulta inicial, a revisão formal de Pedro ainda não constava no GitHub.

**Resultado descartado/ajustado:** não se considerou a indicação de revisão marcada na descrição do PR como comprovação de uma review formal. Não foram registradas execuções de testes inexistentes.

## Encerramento da intervenção

**Prompt:** "foi feita o approve pull request e merge".

**Verificação:** a IA consultou o [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1) e sua lista de reviews, confirmando a aprovação de Pedro Coelho (`DuarteCPedro`) e o [commit de merge](https://github.com/faelpereira10/InvenTree-COPY-/commit/a5e9067be5cf9c0597365a4618e4117d9e68beac) na branch de referência. A documentação acadêmica foi atualizada para refletir os registros reais. A IA não realizou a aprovação nem o merge e não alterou o fork.

O registro desta intervenção está completo. A dupla deve conferir se há outros usos de IA anteriores que ainda precisem ser incluídos.

## Revisão técnica da documentação

**Prompt:** "o professor autorizou o software agora precisamos fazer as verificações e revisões".

**Resultado utilizado:** conferência da especificação, inspeção de arquivos do commit 7a137c894, revisão de requisitos, cenários, diagramas e evidências; registro da autorização informada por Rafael.

**Resultados ajustados:** histórico de códigos de barras e transferência de item fora de estoque condicionados às configurações; cardinalidades opcionais; distinção entre personas inferidas e entrevistas; distinção entre estatísticas históricas originais e dados recalculados. Nenhuma execução de testes foi alegada.

**Verificação:** referências concretas nos documentos e [registro de revisão final](../revisao_final.md). A IA fez inspeção estática; cabe à dupla reproduzir os números históricos, conferir o conteúdo e validar a renderização dos diagramas antes da entrega.

## Sincronização dos documentos da dupla

**Objetivo:** reproduzir os sete arquivos das pastas 01-discovery, 02-processo e 03-requisitos exatamente como fornecidos por Rafael e publicados por Pedro.

**Resultado e verificação:** cópia integral dos arquivos do [commit de origem](https://github.com/DuarteCPedro/TRABALHO-CSI412-26-2/commit/cf80cca84af928172d471099d3ccefc58d0be8b3), reorganização dos caminhos e ajuste dos links internos. As complementações técnicas anteriores que não fazem parte dos textos escolhidos foram preservadas no histórico Git e as ressalvas registradas em [revisao_final.md](../revisao_final.md).

## Ajuste do escopo da modelagem UML

**Solicitação:** Rafael removeu conscientemente o diagrama de sequência e solicitou a atualização das referências remanescentes, sem recriá-lo.

**Resultado e verificação:** foram conferidos os arquivos atuais, removida a correspondência exclusiva do diagrama retirado e ajustadas as contagens e o registro de revisão. Permanecem quatro diagramas e sete correspondências com o código. A exigência de cinco diagramas da especificação está parcialmente atendida. As evidências da intervenção de códigos de barras foram preservadas.
