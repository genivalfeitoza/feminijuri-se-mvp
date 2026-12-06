# FeminiJúri-SE

**MVP de Análise de Dados e Boas Práticas · PUC-Rio**  
**Autor** Genival Francisco da Silva Feitoza  
**Fonte** Tribunal de Justiça de Sergipe  
**Período** Publicações de 2020 a agosto de 2026  
**Versão dos dados** Consolidação F139–F142 de 05/12/2026

## Acesso rápido

- [Abrir o painel público no Power BI](https://app.powerbi.com/view?r=eyJrIjoiZTY1ZTczYmYtMmQxZi00Njc0LTk4NWEtMmRkNmQ0OTQ5OGE3IiwidCI6IjFiYTk1NTkzLTIzZDctNGJhYS1hMWQ2LTNjNWMwMDZlMWQ4NSJ9)
- [Executar a versão versionada do GitHub no Colab](https://colab.research.google.com/github/genivalfeitoza/feminijuri-se-mvp/blob/main/notebooks/FeminiJuri_SE_MVP.ipynb)
- [Ler o notebook no GitHub](notebooks/FeminiJuri_SE_MVP.ipynb)
- [Consultar as fontes, o grão e as regras de divulgação](docs/dados.md)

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

## Reprodução

1. Abra o notebook no Colab e execute todas as células em ordem.
2. O código lê os três CSVs agregados diretamente dos endereços *raw* deste repositório e confere seus hashes. Não é necessário obter arquivos locais ou usar credenciais.
3. Confira as versões no início do notebook. As versões de referência do teste são Python 3.12, pandas 2.2.3 e Matplotlib 3.10.8. As dependências estão em [requirements.txt](requirements.txt).
4. Leia as interpretações após as figuras, as decisões de pré-processamento, a declaração de uso de IA e o checklist no próprio notebook.

## Estrutura

| Caminho | Material |
|---|---|
| [notebooks/](notebooks/) | Entrega em formato Jupyter Notebook |
| [data/](data/) | Séries anuais, distribuição territorial, classes da evidência e hashes |
| [docs/](docs/) | Proveniência, granularidade e limites da publicação |

O painel público apresenta a distribuição territorial agregada. A edição pública reúne contagens municipais pequenas e utiliza apenas as tabelas necessárias à reprodução do MVP. O relatório interno tem escopo e permissões próprios.
