# Proveniência e evidências do FeminiJúri-SE

O FeminiJúri-SE usa publicações da jurisprudência do Tribunal de Justiça de Sergipe. A auditoria de origem registra o acervo de 398.156 julgados e a seleção temporal de 183.560 publicações. A análise reproduzida no notebook usa as três tabelas agregadas dos 315 acórdãos do recorte final. [Portal de Jurisprudência do TJSE](https://www.tjse.jus.br/portal/consultas/jurisprudencia/judicial) · [Dados públicos e manifesto](dados.md#arquivos)

## Formação do corpus

| Etapa | Contagem | Evidência e unidade de observação |
|---|---:|---|
| Acervo de origem | 398.156 | Registros lidos em `TJSE_398156_julgados.csv.gz`, conforme a auditoria de 17/11/2026. |
| Recorte temporal da auditoria | 183.560 | Registros com publicação no recorte de 2020 a 2026. O relatório registra as contagens por ano de publicação. |
| Triagem temática | 4.335 | Identificadores de documentos candidatos no inventário, incluindo 3.864 da triagem original localizados no recorte e 471 candidatos adicionais. |
| Piloto | 20 | Documentos identificados no histórico como usados no piloto e excluídos do corpus principal. |
| Corpus principal | 4.315 | Acórdãos registrados no histórico do projeto após a exclusão dos 20 documentos do piloto. |
| Recorte analítico do MVP | 315 | Acórdãos de 314 processos distintos de segunda instância na consolidação F139–F142, de 05/12/2026. A classificação preliminar registra 126 consumados e 189 tentados. |
| Atribuição territorial | 312 | Acórdãos atribuídos a 54 municípios sergipanos. Outros dois ficaram sem identificação municipal e um indicava fato fora de Sergipe. |

O recorte analítico cobre publicações de janeiro de 2020 a agosto de 2026. A data de publicação é a referência temporal da análise. Para 2026, o relatório de auditoria da fonte apresenta uma contagem anual. A distribuição mensal do acervo bruto e o texto da consulta SQL ao banco de origem ainda precisam ser anexados para verificar o limite mensal nessa etapa. [Extrato dos relatórios originais](evidencias_auditoria.json)

## Arquivos que sustentam as etapas

| Registro de origem | Uso no projeto | Evidência disponível na edição pública |
|---|---|---|
| `relatorio_auditoria.json` | Auditoria do acervo de origem, recorte temporal e composição da triagem | Contagens por ano, totais do recorte e critérios da triagem no extrato de auditoria. |
| `candidatos_ampliados_2020_2026.csv` e `relatorio_inventario_fase2.json` | Identificação dos candidatos e conferência de sua presença no acervo | Contagens de candidatos, documentos encontrados e processos distintos antes da exclusão do piloto. |
| `controle.sqlite3` e `documentos/` | Controle de processamento e armazenamento dos textos extraídos | Descrição do fluxo e registro da pendência de conciliação por identificador do acórdão. |
| `base_315_RESTRITA_NAO_PUBLICAR.csv`, `auditoria_315.csv` e `resumo.json` | Consolidação do recorte, integridade documental e contagens finais | Indicadores agregados e manifesto SHA-256 dos CSVs públicos. O histórico da execução final registra a verificação dos hashes dos 315 documentos de origem. |
| `fato_acordaos.csv` e `mapa_atribuicoes.csv` | Base analítica do painel e atribuições territoriais | Tabela anual, distribuição territorial e classes de evidência na edição pública. |
| `TJSE_315_links_oficiais.csv` | Referências oficiais de consulta | Acesso aos julgados pelo painel público, com inteiro teor no portal do TJSE. |

A presença de um endereço com domínio do TJSE no inventário atesta a identificação do domínio. A abertura de cada endereço é uma verificação distinta. [Acessos públicos do projeto](../README.md#acesso-rápido)

## Alcance da verificação

- **183.560 publicações.** A soma das contagens anuais no relatório de 17/11/2026 confirma o total registrado no recorte da auditoria.
- **4.335 candidatos e 4.315 acórdãos.** O inventário verificou 4.335 identificadores de candidatos presentes no acervo. O histórico registra a exclusão dos 20 documentos do piloto para formar o corpus principal.
- **4.313 arquivos TXT.** O checkpoint de 06/12/2026 registra essa contagem de arquivos na etapa de preparação. A correspondência com os 4.315 acórdãos ainda depende de cruzar os identificadores do corpus com o inventário dos textos e apurar ausências e duplicidades.
- **315 acórdãos e 314 processos.** As tabelas agregadas permitem reproduzir o total de acórdãos e os indicadores do notebook. A conferência do número de processos distintos requer as chaves processuais da base de trabalho.

Os relatórios completos e as bases com identificadores ou textos individuais são registros de trabalho do projeto. O [extrato público de auditoria](evidencias_auditoria.json) conserva as contagens dos relatórios sem divulgar esses campos.

## Datas e comparação populacional

A unidade temporal das tabelas é o ano do campo de publicação da base de origem. A conferência dirigida dos 38 registros sinalizados no controle interno na [consulta processual do TJSE](https://www.tjse.jus.br/portal/consultas/nova-consulta-processual) permitiu associar 26 acórdãos a movimentos de disponibilização. Para esses 26, a data da base vem de 9 a 56 dias após o movimento. Em um caso, a disponibilização e a data da base pertencem a anos distintos. Os outros 12 não tiveram a data verificada no andamento público. Essa seleção dirigida não estima a frequência de divergências entre os 315 acórdãos.

Julgamento, envio ao diário, disponibilização e publicação são eventos diferentes. O [art. 4º, § 3º, da Lei 11.419/2006](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/lei/l11419.htm) distingue a publicação da disponibilização. O [TJSE passou a publicar atos judiciais no DJEN em 06/09/2024](https://agencia.tjse.jus.br/noticias/item/15196-a-partir-de-hoje-06-09-os-atos-processuais-do-tjse-serao-publicados-no-djen). A série preserva o ano do campo original. O controle não certifica datas individuais nem permite calcular prazos.

Na H5, as [estimativas do IBGE para 2026](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2026/estimativa_dou_2026.pdf#page=41) foram transcritas na seção 5.7 do notebook. A soma das 75 populações foi confrontada com o [total estadual](https://www.ibge.gov.br/cidades-e-estados/se/). Os resultados comparam a produção jurisprudencial acumulada com a população de referência. A seção documenta o corte de cinco acórdãos, a sensibilidade a uma unidade adicional e o cálculo da proporção conjunta.
