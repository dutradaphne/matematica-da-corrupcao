# A Matemática da Corrupção: como redes de influência e concentração de poder podem criar vulnerabilidades institucionais

> *Projeto de pesquisa quantitativa e computacional sobre a relação entre concentração de poder político, qualidade institucional e corrupção entre países, desenvolvido no âmbito do programa trainee do **FEA.dev**.*

## Resumo

Ao longo da história, as estruturas políticas variaram entre regimes autocráticos e sistemas democráticos dotados de mecanismos de freios e contrapesos. Ainda assim, a corrupção permaneceu um desafio transversal às sociedades. Segundo Robert Klitgaard (1988), o fenômeno é favorecido pelo monopólio do poder e pela ausência de mecanismos de responsabilização, enquanto Susan Rose-Ackerman (1999) o analisa sob a ótica dos incentivos econômicos e institucionais.

Embora a intuição sugira que maior concentração de poder implica maiores níveis de corrupção, a literatura indica que essa relação não é necessariamente linear (Montinola & Jackman, 2002). Este projeto utiliza métodos quantitativos, estatísticos e computacionais para investigar em que medida a concentração de poder político explica os níveis de corrupção entre países, além de explorar seus desdobramentos macroeconômicos e sociais.

## Autoras

* [Ana Carolina Bailez Viana](https://github.com/SEU-USUARIO)
* [Daffny Cordeiro Lemos Dutra](https://github.com/SEU-USUARIO)
* [Isabela Suemi Aoki](https://github.com/SEU-USUARIO)
* [Maria Luísa Espontão Ramos](https://github.com/SEU-USUARIO)
* [Nathaly Ambrosio de Araujo](https://github.com/SEU-USUARIO)

### Questões de Pesquisa

1. Qual é a natureza (linear ou não linear) e a intensidade da relação entre concentração de poder e corrupção?
2. A democratização reduz a corrupção por si só ou depende de outras características institucionais e econômicas?
3. Como a dinâmica entre concentração de poder e corrupção se reflete em indicadores fiscais, crescimento econômico e desenvolvimento humano?

## Bases de Dados

Os dados são extraídos via APIs, repositórios públicos e técnicas de *web scraping*, sendo posteriormente tratados, padronizados e integrados em um painel por **país e ano**.

### 1. Variáveis Principais (Corrupção e Estrutura de Poder)

| Base de Dados | Instituição | Escopo e Indicadores Utilizados |
| :--- | :--- | :--- |
| [**V-Dem**](https://www.v-dem.net/data/the-v-dem-dataset/) | Varieties of Democracy | Distribuição de poder, independência institucional, limitação do Executivo e corrupção política. |
| [**DPI**](https://data.iadb.org/dataset/the-database-of-political-institutions-dpi-2023) | Banco Interamericano de Desenvolvimento (BID) | Fragmentação do poder político, composição partidária e mecanismos de *checks and balances*. |
| [**CPI**](https://www.transparency.org/en/cpi/2025) | Transparency International | Índice de percepção da corrupção no setor público (*variável dependente*). |
| [**WGI**](https://www.worldbank.org/en/publication/worldwide-governance-indicators) | Banco Mundial | Governança, controle da corrupção e qualidade institucional. |
| [**QoG**](https://www.gu.se/en/quality-government/qog-data/data-downloads/standard-dataset) | Universidade de Gotemburgo (QoG Institute) | Painel consolidado (país × ano) que integra indicadores políticos, institucionais e socioeconômicos de diversas bases (V-Dem, DPI, WGI, CPI, WDI, PNUD, IBP e RSF). |
| [**Open Budget Survey**](https://internationalbudget.org/open-budget-survey/) | International Budget Partnership (IBP) | Transparência orçamentária, participação pública e capacidade de fiscalização fiscal dos governos. |
| [**World Press Freedom Index**](https://rsf.org/en/index) | Repórteres Sem Fronteiras (RSF) | Liberdade de imprensa como medida de fiscalização externa e *accountability* institucional. |

### 2. Variáveis de Controle e Desdobramentos (Macroeconomia e Sociedade)

| Dimensão | Fontes Principais | Indicadores |
| :--- | :--- | :--- |
| **Macroeconômica e Financeira** | [FMI (WEO)](https://data.imf.org/datasets/WEO), [FRED](https://fred.stlouisfed.org/), [Yahoo Finance](https://finance.yahoo.com/) | Crescimento do PIB, endividamento público, resultado fiscal, inflação, taxas de juros e câmbio. |
| **Social** | [WDI (Banco Mundial)](https://datatopics.worldbank.org/world-development-indicators/), [PNUD](https://hdr.undp.org/data-center) | Índice de Desenvolvimento Humano (IDH), pobreza, desigualdade de renda, educação e saúde. |

## Metodologia

O desenvolvimento da pesquisa está estruturado em seis etapas sequenciais, concebidas para mitigar o viés de confirmação e assegurar consistência estatística:

1. **Coleta e Tratamento de Dados:** Extração, compatibilização histórica entre as diferentes fontes, padronização de escalas e tratamento de *outliers* (preservando observações atípicas que refletem realidades políticas e institucionais concretas).
2. **Análise Exploratória de Dados (EDA):** Avaliação de distribuições, medidas de dispersão, séries históricas e identificação preliminar de padrões lineares e não lineares entre países.
3. **Inferência Estatística:** Aplicação de correlações (Pearson, Spearman e Kendall), testes de hipóteses, diagnóstico de multicolinearidade (`VIF`), testes de estacionariedade (`ADF` e `KPSS`) e testes de causalidade de Granger.
4. **Modelagem:**
   * *Abordagem Econométrica:* Regressões lineares múltiplas, modelos com dados em painel, regressões polinomiais, Modelos Aditivos Generalizados (`GAM`) e modelos autorregressivos.
   * *Aprendizado de Máquina:* Algoritmos `Random Forest` e `Gradient Boosting` para capturar relações não lineares complexas, contrastando ganhos de desempenho preditivo com a perda de interpretabilidade.
5. **Avaliação e Validação:** Mensuração por meio de $R^2$, $R^2$ ajustado, `MAE`, `RMSE`, critérios de informação (`AIC` e `BIC`), análise de resíduos e validação fora da amostra (*out-of-sample*).
6. **Análise de Desdobramentos:** Investigação complementar da associação entre níveis de corrupção, eficiência do gasto público, condução de política fiscal e monetária, investimento e indicadores sociais.

**Ferramentas Computacionais:** O projeto é desenvolvido em `Python`, utilizando as bibliotecas `Pandas`, `NumPy`, `SciPy`, `Statsmodels`, `Linearmodels`, `Scikit-learn`, `Matplotlib` e `Seaborn`.

## Organização do Repositório

```text
.
├── data/              # Arquivos de dados do projeto
│   ├── external/      # Dados obtidos de fontes externas
│   ├── interim/       # Dados intermediários em processo de transformação
│   ├── processed/     # Base final consolidada para modelagem
│   └── raw/           # Dados originais e imutáveis
├── docs/              # Documentação gerada via mkdocs
├── models/            # Modelos treinados, serializados e resumos estatísticos
├── notebooks/         # Jupyter Notebooks de análise exploratória e testes
├── references/        # Dicionários de dados e manuais metodológicos das bases
├── src/               # Código-fonte modularizado
│   ├── data/          # Scripts de coleta, limpeza e integração
│   ├── deployment/    # Scripts para implantação e visualização
│   └── model/         # Scripts de modelagem estatística e aprendizado de máquina
├── app.py             # Aplicação interativa em Streamlit
├── pyproject.toml     # Gerenciamento de dependências (Poetry)
├── poetry.lock        # Registro de versões das dependências
└── README.md          # Documentação geral do projeto
```
## Planejamento e Cronograma

O desenvolvimento do projeto está organizado em cinco fases, integrando a metodologia definida à estrutura do repositório até a apresentação final no início do próximo semestre.

| Fase | Período Estimado | Atividades Principais | Entregáveis no Repositório |
| :--- | :--- | :--- | :--- |
| **1. Estruturação e Coleta** | Nov/2026 – Dez/2026 | Definição do recorte temporal e de países; download das bases brutas (QoG, IBP, RSF e controles); documentação das variáveis selecionadas. | `data/raw/`, `references/` e `README.md` |
| **2. Tratamento e Integração** | Dez/2026 – Jan/2027 | Limpeza, padronização de códigos de país (`ISO-3`) e escalas (ex.: ajuste de escala do RSF), tratamento de *missing values* e consolidação do painel. | `src/data/`, `data/interim/` e `data/processed/` |
| **3. EDA e Inferência Estatística** | Jan/2027 | Análise exploratória, visualizações de tendências, testes de correlação, `VIF`, estacionariedade (`ADF`/`KPSS`) e causalidade de Granger. | `notebooks/` |
| **4. Modelagem e Validação** | Jan/2027 – Fev/2027 | Estimação dos modelos econométricos (painel, polinomial, `GAM`) e de *Machine Learning* (`Random Forest`, `Gradient Boosting`), validação *out-of-sample* e análise de desdobramentos macro/sociais. | `src/model/` e `models/` |
| **5. Visualização e Apresentação** | Fev/2027 – Mar/2027 | Construção do aplicativo interativo em Streamlit, consolidação dos resultados, revisão da documentação e ensaio da apresentação final. | `app.py`, `src/deployment/` e `docs/` |

## Referências Bibliográficas

### Corrupção, Concentração de Poder e Instituições

* ACEMOGLU, Daron; JOHNSON, Simon. **Unbundling Institutions.** *Journal of Political Economy*, 2005. [Acesso](https://doi.org/10.1086/432166)
* KLITGAARD, Robert. **Controlling Corruption.** *University of California Press*, 1988. [Acesso](https://www.jstor.org/stable/10.1525/j.ctt1pnj3b)
* LEDERMAN, Daniel; LOAYZA, Norman V.; SOARES, Rodrigo R. **Accountability and Corruption: Political Institutions Matter.** *Economics & Politics*, 2005. [Acesso](https://doi.org/10.1111/j.1468-0343.2005.00145.x)
* MONTINOLA, Gabriella R.; JACKMAN, Robert W. **Sources of Corruption: A Cross-Country Study.** *British Journal of Political Science*, 2002. [Acesso](https://doi.org/10.1017/S0007123402000066)
* ROSE-ACKERMAN, Susan. **Corruption and Government: Causes, Consequences, and Reform.** *Cambridge University Press*, 1999. [Acesso](https://www.cambridge.org/core/books/corruption-and-government/94925B501D79FA0357060F5489DE2F1F)
* TREISMAN, Daniel. **The Causes of Corruption: A Cross-National Study.** *Journal of Public Economics*, 2000. [Acesso](https://doi.org/10.1016/S0047-2727(99)00092-4)

### Consequências Econômicas e Sociais da Corrupção

* MAURO, Paolo. **Corruption and Growth.** *The Quarterly Journal of Economics*, 1995. [Acesso](https://doi.org/10.2307/2946696)
* MAURO, Paolo. **Corruption and the Composition of Government Expenditure.** *Journal of Public Economics*, 1998. [Acesso](https://www.sciencedirect.com/science/article/pii/S0047272798000255)

### Estudos Empíricos e Aplicações Matemáticas

* BOAS, Taylor C.; HIDALGO, F. Daniel; RICHARDSON, Neal P. **The Spoils of Victory: Campaign Donations and Government Contracts in Brazil.** *The Journal of Politics*, 2014. [Acesso](https://doi.org/10.1017/S002238161300145X)
* FERRAZ, Claudio; FINAN, Frederico. **Electoral Accountability and Corruption: Evidence from the Audits of Local Governments.** *American Economic Review*, 2011. [Acesso](https://doi.org/10.1257/aer.101.4.1274)
* RIBEIRO, Haroldo V. et al. **The Dynamical Structure of Political Corruption Networks.** *Journal of Complex Networks*, 2018. [Acesso](https://doi.org/10.1093/comnet/cny002)

## Autoras

* [Ana Carolina Bailez Viana](https://github.com/SEU-USUARIO)
* [Daffny Cordeiro Lemos Dutra](https://github.com/SEU-USUARIO)
* [Isabela Suemi Aoki](https://github.com/SEU-USUARIO)
* [Maria Luísa Espontão Ramos](https://github.com/SEU-USUARIO)
* [Nathaly Ambrosio de Araujo](https://github.com/SEU-USUARIO)
