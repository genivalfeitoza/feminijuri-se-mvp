# Dados públicos do FeminiJúri-SE

Fonte de origem: [jurisprudência do Tribunal de Justiça de Sergipe](https://www.tjse.jus.br/portal/consultas/jurisprudencia/judicial). O congelamento da consolidação F139–F142 é de **5 de dezembro de 2026**. A janela é definida pela publicação do acórdão, de 2020 até agosto de 2026.

## Arquivos

[Explore a pasta no GitHub](https://github.com/genivalfeitoza/feminijuri-se-mvp/tree/193e1cd4cd5bdbabe34bf3870ef243a9e97b618a/data). Os links dos arquivos apontam para a revisão que o notebook usa.

| Arquivo | Grão público | Linhas | Total de acórdãos |
|---|---|---:|---:|
| [publicacoes_anuais.csv](https://raw.githubusercontent.com/genivalfeitoza/feminijuri-se-mvp/193e1cd4cd5bdbabe34bf3870ef243a9e97b618a/data/publicacoes_anuais.csv) | Ano registrado na base × modalidade preliminar | 14 | 315 |
| [distribuicao_territorial.csv](https://raw.githubusercontent.com/genivalfeitoza/feminijuri-se-mvp/193e1cd4cd5bdbabe34bf3870ef243a9e97b618a/data/distribuicao_territorial.csv) | Município divulgado ou faixa territorial agregada | 20 | 315 |
| [qualidade_evidencia.csv](https://raw.githubusercontent.com/genivalfeitoza/feminijuri-se-mvp/193e1cd4cd5bdbabe34bf3870ef243a9e97b618a/data/qualidade_evidencia.csv) | Classe da evidência territorial | 11 | 315 |

Os CSVs usam UTF‑8 e vírgula como separador. Cada tabela é uma visão do mesmo conjunto. O notebook verifica o [manifesto SHA‑256](https://raw.githubusercontent.com/genivalfeitoza/feminijuri-se-mvp/193e1cd4cd5bdbabe34bf3870ef243a9e97b618a/data/manifesto.json) antes da análise.

## Regras dos CSVs desta entrega

- Os 18 municípios com pelo menos cinco acórdãos atribuídos são divulgados individualmente no total do período. Os outros 36 municípios com atribuições somam 70 acórdãos e formam um único grupo.
- Os três acórdãos sem atribuição municipal sergipana são preservados em uma faixa própria. A consolidação registrou dois sem identificação e um fora de Sergipe.
- As tabelas não disponibilizam relações entre município e caso, desagregação municipal por modalidade, datas individuais, identificadores ou links de julgados.
- A unidade de contagem é o acórdão. A publicação pode ocorrer em data distinta da do fato, e a procedência judicial pode ser evidência indireta de localização. As modalidades são classificações preliminares da pesquisa.
- A auditoria de origem registra **398.156 julgados lidos** e **183.560 publicações** no recorte de 2020 a 2026. A análise pública é reproduzível sobre os 315 acórdãos representados nas tabelas agregadas. A [proveniência](proveniencia.md) descreve a seleção, o piloto e a conciliação dos documentos por identificador. O [extrato público dos relatórios](evidencias_auditoria.json) traz as contagens de origem.

O painel público oferece consulta complementar, com totais por município e 303 referências individuais ao portal oficial. A cobertura da consulta é menor que a do conjunto analítico. Os indicadores preservam os 315 acórdãos do recorte, inclusive os que ficam fora da listagem individual. A ferramenta de jurisprudência do Tribunal observa as limitações dos feitos em segredo de justiça. [Regimento Interno do TJSE, art. 245](https://www.tjse.jus.br/portal/arquivos/documentos/publicacoes/legislacao/tjse/novo_regimento_interno_tjse.pdf?v=29092025#page=111) · [Resolução CNJ nº 121/2010](https://atos.cnj.jus.br/atos/detalhar/atos-normativos?documento=92)

Os agregados são disponibilizados para esta entrega acadêmica. A documentação não atribui licença de redistribuição ao acervo ou aos documentos judiciais de origem.

## População e cálculo da H5

A seção 5.7 do [notebook](../notebooks/FeminiJuri_SE_MVP.ipynb) contém a transcrição das 75 populações municipais do [IBGE, referência de 1º de julho de 2026](https://ftp.ibge.gov.br/Estimativas_de_Populacao/Estimativas_2026/estimativa_dou_2026.pdf#page=41). A chave é o nome do município e a unidade é a pessoa residente. O código verifica unicidade, preenchimento, positividade e igualdade com a [população de Sergipe](https://www.ibge.gov.br/cidades-e-estados/se/) de 2.307.255 pessoas.

O cruzamento um a um usa os 18 municípios nomeados no CSV. O numerador estadual preserva 242 atribuições nesses municípios e 70 nos demais municípios representados. Os três acórdãos sem atribuição sergipana são excluídos do numerador. O denominador estadual inclui os 75 municípios, mesmo os 21 sem atribuições. O cálculo por 100 mil usa a razão dos totais acumulados e a população fixa de referência.
