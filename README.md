# FeminiJúri-SE

**MVP de Análise de Dados e Boas Práticas · PUC-Rio**  
**Autor** Genival Francisco da Silva Feitoza  
**Fonte** Tribunal de Justiça de Sergipe  
**Período** Publicações de 2020 a agosto de 2026  
**Versão dos dados** Consolidação F139–F142 de 05/12/2026

## Acesso rápido

- [Abrir o Panorama territorial no Power BI](https://app.powerbi.com/view?r=eyJrIjoiZTY1ZTczYmYtMmQxZi00Njc0LTk4NWEtMmRkNmQ0OTQ5OGE3IiwidCI6IjFiYTk1NTkzLTIzZDctNGJhYS1hMWQ2LTNjNWMwMDZlMWQ4NSJ9) (sem login)
- [Abrir a Consulta Jurisprudencial por município](https://app.powerbi.com/view?r=eyJrIjoiZTY1ZTczYmYtMmQxZi00Njc0LTk4NWEtMmRkNmQ0OTQ5OGE3IiwidCI6IjFiYTk1NTkzLTIzZDctNGJhYS1hMWQ2LTNjNWMwMDZlMWQ4NSJ9&pageName=88b645ef42051eb8f343) (sem login)
- [Executar a versão versionada do GitHub no Colab](https://colab.research.google.com/github/genivalfeitoza/feminijuri-se-mvp/blob/main/notebooks/FeminiJuri_SE_MVP.ipynb)
- [Ler o notebook no GitHub](notebooks/FeminiJuri_SE_MVP.ipynb)
- [Consultar as fontes, o grão e as regras de divulgação](docs/dados.md)
- [Ver a proveniência, o extrato de auditoria e o alcance da verificação](docs/proveniencia.md)

## Projeto e resultados

O FeminiJúri-SE organiza publicações judiciais do TJSE relacionadas a feminicídio para analisar a composição preliminar do recorte, a distribuição temporal e as atribuições municipais em Sergipe.

| Indicador | Resultado |
|---|---:|
| Acórdãos do recorte | 315 |
| Processos distintos na consolidação | 314 |
| Classificados preliminarmente como consumados | 126 (40%) |
| Classificados preliminarmente como tentados | 189 (60%) |
| Acórdãos com município sergipano atribuído | 312 (99,05%) |
| Municípios representados | 54 de 75 |

No recorte, 2025 teve 64 publicações e 2026 registrou 42 até agosto. Aracaju, Nossa Senhora do Socorro e Itabaiana somam 132 acórdãos atribuídos, ou 42,31% dos 312 com município sergipano atribuído. A unidade de contagem é o **acórdão**, o ano é o de publicação e a atribuição municipal pode se apoiar em evidência indireta. Esses resultados descrevem o conjunto selecionado de publicações.

## Como a base foi construída

| Etapa | Volume | Critério |
|---|---:|---|
| Acervo inicial do TJSE | 398.156 registros | Total lido na auditoria da base de origem. |
| Recorte temporal da auditoria | 183.560 publicações | Total do recorte de 2020 a 2026 registrado na auditoria. O MVP analisa publicações de janeiro de 2020 a agosto de 2026. |
| Triagem temática | 4.335 candidatos | Busca por termos, referências penais e indícios de possível relação com feminicídio. |
| Corpus analisado | 4.315 acórdãos | Corpus registrado após a exclusão dos 20 documentos do piloto. |
| Recorte do MVP | 315 acórdãos | Casos classificados preliminarmente como consumados ou tentados, em 314 processos de segunda instância. |

A etapa final de revisão humana abrangeu 131 acórdãos e registrou 129 atribuições e dois casos sem identificação. Com as 183 atribuições preservadas das etapas anteriores, o recorte chegou a 312 atribuições em 54 municípios sergipanos. Dois acórdãos ficaram sem município identificado e um indicava fato fora de Sergipe. A integridade dos 315 documentos foi conferida por SHA-256. Uma atribuição apoiada em procedência judicial permanece indireta, pois a origem do processo, por si só, não confirma o local do fato.

Os 4.313 arquivos TXT são uma contagem histórica do inventário de preparação. A correspondência com o corpus de 4.315 acórdãos ainda depende de conferência por identificador. [Proveniência e evidências do funil](docs/proveniencia.md).

O notebook documenta o funil, as variáveis e os limites da análise. Os agregados públicos permitem reproduzir os gráficos. O material de origem para refazer a triagem e a revisão individual permanece restrito. [Fonte, granularidade e regras de divulgação](docs/dados.md).

## Como o feminicídio é tratado na legislação

| Período | Regime jurídico |
|---|---|
| Antes de 10/03/2015 | O homicídio era enquadrado no art. 121 do Código Penal, com as qualificadoras e agravantes cabíveis. Em 2006, a Lei Maria da Penha incluiu a violência contra a mulher na forma da lei específica na agravante geral do art. 61, II, “f”. |
| De 10/03/2015 a 09/10/2024 | A Lei nº 13.104/2015 tornou o feminicídio **qualificadora do homicídio**, com pena de reclusão de 12 a 30 anos para o homicídio qualificado. |
| Desde 10/10/2024 | A Lei nº 14.994/2024 prevê o feminicídio como **crime autônomo** no art. 121-A do Código Penal, punido com reclusão de 20 a 40 anos. O tipo exige razões da condição de mulher, caracterizadas por violência doméstica e familiar ou por menosprezo ou discriminação à condição de mulher. |

A qualificadora estabelece a faixa de pena da forma qualificada do delito. A agravante genérica atua na segunda fase da dosimetria quando a mesma circunstância não integra nem qualifica o crime. A lei penal mais gravosa não retroage. O regime jurídico considera a data do fato, enquanto as séries do projeto usam a data de publicação do acórdão. A seção 2.3 do [notebook](notebooks/FeminiJuri_SE_MVP.ipynb) explica também a consumação, a tentativa, a lesão corporal, a desistência voluntária e o arrependimento eficaz.

**Legislação oficial** · [Código Penal](https://www.planalto.gov.br/ccivil_03/decreto-lei/del2848compilado.htm) · [Lei Maria da Penha](https://www.planalto.gov.br/ccivil_03/_ato2004-2006/2006/lei/l11340.htm) · [Lei nº 13.104/2015](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2015/lei/l13104.htm) · [Lei nº 14.994/2024](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2024/lei/l14994.htm) · [Constituição Federal](https://www.planalto.gov.br/ccivil_03/constituicao/constituicao.htm)

## Reprodução

1. Abra o notebook no Colab, conecte o ambiente de Python e escolha **Ambiente de execução → Executar tudo**.
2. O código lê os três CSVs da [revisão usada na análise](https://github.com/genivalfeitoza/feminijuri-se-mvp/tree/193e1cd4cd5bdbabe34bf3870ef243a9e97b618a/data), confere cada SHA-256 e exibe os dados. A seção 5.6 recalcula os indicadores da conclusão. Os [links diretos para os arquivos](docs/dados.md#arquivos) permitem conferi-los pelo navegador.
3. Confira as versões no início do notebook. As versões de referência do teste são Python 3.12, pandas 2.2.3 e Matplotlib 3.10.8. As dependências estão em [requirements.txt](requirements.txt).
4. Leia as interpretações após as figuras, as decisões de pré-processamento, a declaração de uso de IA e o checklist no próprio notebook.

## Estrutura

| Caminho | Material |
|---|---|
| [notebooks/](notebooks/) | Entrega em formato Jupyter Notebook |
| [data/](data/) | Séries anuais, distribuição territorial, classes da evidência e hashes |
| [docs/](docs/) | Proveniência, granularidade e limites da publicação |

O repositório público contém tabelas agregadas e reúne as contagens municipais inferiores a cinco em um grupo. O painel público no Power BI abre sem login e permite consultar os acórdãos por município, com acesso ao inteiro teor no portal do TJSE.
