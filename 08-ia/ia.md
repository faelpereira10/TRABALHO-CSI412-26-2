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

A IA consultou arquivos reais do fork no commit de referência, especialmente version.py, custom.md, api.py, BarcodeScanDialog.tsx e test_barcode.py. Rafael apresentou a saída do terminal confirmando as branches e o commit de referência. A dupla ainda deve revisar as afirmações, verificar as referências e registrar as verificações finais e a revisão humana.

Não foram executados testes do software pela IA. Este registro deverá ser atualizado conforme o trabalho evoluir.

## Restauração da documentação existente

**Prompt:** "cria todos os arquivos com suas devidas informações sem criar muita ideias apenas oq se pede a descrição do trabalho e seguindo ao máximo possível a analise ja feita enviada no arquivo arquivos_organizados".

**Resultado utilizado:** restauração dos arquivos originais da dupla a partir do repositório de Pedro Coelho, preservando os textos e diagramas Mermaid, organização das oito pastas e redação dos índices e de duas questões éticas fundamentadas na análise existente.

**Verificação:** comparação com a estrutura e o conteúdo do relatório `arquivos_organizados.pdf` e com os arquivos do repositório original. Os documentos preservados não foram revalidados integralmente no código nesta etapa. A dupla deverá revisar as evidências e completar o registro de usos anteriores de IA que não estejam neste histórico.

## Implementação experimental e verificação

**Prompt:** "oq devo corrigir no arquivo faça o passo a passo completo mas sem muita explicação". O usuário apresentou em seguida o link do [PR #1](https://github.com/faelpereira10/InvenTree-COPY-/pull/1).

**Resultado utilizado:** instruções para alterar o arquivo custom.md, exemplo HTTP e descrição da lógica de seleção dos plugins, além de comandos Git e organização das evidências.

**Verificação:** Rafael publicou as alterações em dois commits. A IA consultou o diff real, o serializer, o código da API, a documentação de autenticação e os testes existentes. A comparação confirmou o escopo documental. Não foram executados testes funcionais; a revisão formal de Pedro não foi encontrada no GitHub.

**Resultado descartado/ajustado:** não se considerou a indicação de revisão marcada na descrição do PR como comprovação de uma review formal. Não foram registradas execuções de testes inexistentes.
