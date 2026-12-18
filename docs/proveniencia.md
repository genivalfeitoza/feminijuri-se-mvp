# Proveniência e evidências do FeminiJúri-SE

O FeminiJúri-SE usa publicações da jurisprudência do Tribunal de Justiça de Sergipe. A auditoria de origem registra o acervo de 398.156 julgados e a seleção temporal de 183.560 publicações. A análise reproduzida no notebook usa as três tabelas agregadas dos 315 acórdãos do recorte final. [Portal de Jurisprudência do TJSE](https://www.tjse.jus.br/portal/consultas/jurisprudencia/judicial) · [Dados públicos e manifesto](dados.md#arquivos)

## Formação do corpus

| Etapa | Contagem | Evidência e unidade de observação |
|---|---:|---|
| Acervo de origem | 398.156 | Registros lidos em `TJSE_398156_julgados.csv.gz`, conforme a auditoria de 17/11/2026. |
| Recorte temporal da auditoria | 183.560 | Registros com publicação no recorte de 2020 a 2026. O relatório registra as contagens por ano de publicação. |
| Triagem temática | 4.335 | Identificadores de documentos candidatos no inventário, incluindo 3.864 da triagem original localizados no recorte e 471 candidatos adicionais. |
| Piloto | 20 | Documentos identificados no histórico como usados no piloto e excluídos do corpus principal. |
| Corpus principal | 4.315 | Acórdãos de 4.303 processos distintos após a retirada dos 20 identificadores do piloto. |
| Recorte analítico do MVP | 315 | Acórdãos de 314 processos distintos de segunda instância na consolidação F139–F142, de 05/12/2026. A classificação preliminar registra 126 consumados e 189 tentados. |
| Atribuição territorial | 312 | Acórdãos atribuídos a 54 municípios sergipanos. Outros dois ficaram sem identificação municipal e um indicava fato fora de Sergipe. |

O recorte analítico cobre publicações de janeiro de 2020 a agosto de 2026. A análise usa o ano registrado no campo de publicação da base. Para 2026, o relatório de auditoria da fonte apresenta uma contagem anual. A distribuição mensal do acervo bruto e o texto da consulta SQL ao banco de origem ainda precisam ser anexados para verificar o limite mensal nessa etapa. [Extrato dos relatórios originais](evidencias_auditoria.json)

## Arquivos que sustentam as etapas

| Registro de origem | Uso no projeto | Evidência disponível na edição pública |
|---|---|---|
| `relatorio_auditoria.json` | Auditoria do acervo de origem, recorte temporal e composição da triagem | Contagens por ano, totais do recorte e critérios da triagem no extrato de auditoria. |
| `candidatos_ampliados_2020_2026.csv` e `relatorio_inventario_fase2.json` | Identificação dos candidatos e conferência de sua presença no acervo | Contagens de candidatos, documentos encontrados e processos distintos antes da exclusão do piloto. |
| `controle.sqlite3` e `documentos/` | Controle de processamento e armazenamento dos textos extraídos | Conciliação por identificador entre candidatos, piloto, lista de arquivos TXT e recorte analítico. |
| `base_315_RESTRITA_NAO_PUBLICAR.csv`, `auditoria_315.csv` e `resumo.json` | Consolidação do recorte, integridade documental e contagens finais | Indicadores agregados e manifesto SHA-256 dos CSVs públicos. O histórico da execução final registra a verificação dos hashes dos 315 documentos de origem. |
| `fato_acordaos.csv` e `mapa_atribuicoes.csv` | Base analítica do painel e atribuições territoriais | Tabela anual, distribuição territorial e classes de evidência na edição pública. |
| `TJSE_315_links_oficiais.csv` | Referências oficiais de consulta | A consulta individual do painel contém 303 referências. Os indicadores agregados abrangem as 315 decisões. |

A presença de um endereço com domínio do TJSE no inventário atesta a identificação do domínio. A abertura de cada endereço é uma verificação distinta. [Acessos públicos do projeto](../README.md#acesso-rápido)

## Alcance da verificação

- **183.560 publicações.** A soma das contagens anuais no relatório de 17/11/2026 confirma o total registrado no recorte da auditoria.
- **4.335 candidatos e 4.315 acórdãos.** O inventário verificou 4.335 identificadores de candidatos presentes no acervo. Os 20 identificadores do piloto estavam no inventário. A diferença entre os conjuntos reproduz o corpus de 4.315 acórdãos.
- **4.313 arquivos TXT.** A conciliação de 18/12/2026 comparou o nome de cada TXT, sem extensão, com o identificador do acórdão no corpus. Os 4.313 nomes são únicos e todos correspondem ao corpus. A listagem não contém arquivos de tamanho zero. Faltam dois textos, um de 2022 e um de 2025, ambos fora dos 315 selecionados. A verificação de presença e tamanho não avalia a qualidade do conteúdo.
- **315 acórdãos e 314 processos.** As tabelas agregadas permitem reproduzir o total de acórdãos e os indicadores do notebook. O cruzamento interno encontrou os 315 identificadores na lista de TXT e confirmou os 314 processos distintos do recorte. A reexecução dessa etapa depende das chaves de trabalho restritas.

Os relatórios completos e as bases com identificadores ou textos individuais são registros de trabalho do projeto. O [extrato público de auditoria](evidencias_auditoria.json) conserva as contagens dos relatórios sem divulgar esses campos.

### Conferência por ano registrado na base

| Ano | Acórdãos do corpus | TXT correspondentes | Sem TXT | Acórdãos do MVP com TXT |
|---|---:|---:|---:|---:|
| 2020 | 682 | 682 | 0 | 40 |
| 2021 | 625 | 625 | 0 | 38 |
| 2022 | 676 | 675 | 1 | 55 |
| 2023 | 561 | 561 | 0 | 31 |
| 2024 | 585 | 585 | 0 | 45 |
| 2025 | 697 | 696 | 1 | 64 |
| 2026 até agosto | 489 | 489 | 0 | 42 |
| **Total** | **4.315** | **4.313** | **2** | **315** |

A última coluna é um subconjunto dos TXT correspondentes. A cobertura do recorte não elimina a necessidade de verificar as duas ausências em uma eventual revisão da triagem.

## Datas e comparação populacional

A série usa o ano registrado no campo de publicação da base de origem. A [consulta processual do TJSE](https://www.tjse.jus.br/portal/consultas/nova-consulta-processual) permitiu relacionar 26 dos 38 acórdãos sinalizados a movimentos de disponibilização. A data da base ficou entre 9 e 56 dias depois da disponibilização nesses 26 casos. Em um deles, as datas pertencem a anos distintos. A seleção foi dirigida a divergências e não permite estimar a frequência de problemas no conjunto dos 315 acórdãos.

| Fonte de conferência | Acórdãos | Evidência |
|---|---:|---|
| [Diário da Justiça de Sergipe](https://www.tjse.jus.br/diario/internet/pesquisar.wsp) | 18 | Acórdãos localizados em 16 edições estaduais. |
| [Diário de Justiça Eletrônico Nacional](https://comunica.pje.jus.br/consulta) | 8 | Um vínculo ativo por acórdão, com a mesma data de disponibilização do andamento do TJSE. |
| Consulta restrita | 12 | A conferência pública das datas foi interrompida. |
| **Total** | **38** | **26 acórdãos localizados nos diários e 12 sem verificação pública da data.** |

**Como a consulta ao DJEN foi conferida.** Em 18/12/2026, a pesquisa pelo número único dos oito processos retornou nove comunicações. A conferência exigiu coincidência do tribunal, processo, meio, data de disponibilização e número do acórdão indicado no texto, com situação ativa. Uma comunicação adicional ocorreu em outro dia e não continha o número do acórdão pesquisado. O resumo da execução registrou oito correspondências e nenhuma data explícita de publicação. Os identificadores, os textos judiciais e o arquivo individual de conferência permanecem fora do repositório público.

Julgamento, envio ao diário, disponibilização e publicação são eventos diferentes. O [art. 4º, § 3º, da Lei 11.419/2006](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/lei/l11419.htm) distingue a publicação da disponibilização. O [TJSE passou a publicar atos judiciais no DJEN em 06/09/2024](https://agencia.tjse.jus.br/noticias/item/15196-a-partir-de-hoje-06-09-os-atos-processuais-do-tjse-serao-publicados-no-djen). A série preserva o ano do campo original. O controle não certifica datas individuais nem permite calcular prazos.

Na H5, as [estimativas do IBGE para 2026](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2026/estimativa_dou_2026.pdf#page=41) foram transcritas na seção 5.7 do notebook. A soma das 75 populações foi confrontada com o [total estadual](https://www.ibge.gov.br/cidades-e-estados/se/). Os resultados comparam a produção jurisprudencial acumulada com a população de referência. A seção documenta o corte de cinco acórdãos, a sensibilidade a uma unidade adicional e o cálculo da proporção conjunta.
