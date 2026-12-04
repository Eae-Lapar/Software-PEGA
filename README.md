
# PEGA — Pollution, Emissions, and Gases in the Atmosphere

**PEGA Software:** https://pega.projetoozoniomover.org/

**O₃ Mover Project Website:** https://projetoozoniomover.org/

PEGA (Pollution, Emissions, and Gases in the Atmosphere) is a scientific software application developed within the O₃ Mover Project, designed for the preparation, processing, and analysis of atmospheric emission inventories.

The software combines knowledge of atmospheric sciences, emission estimation methodologies, and computational techniques, enabling emission calculations, chemical speciation, temporal and spatial allocation, scientific visualization, and data preparation for atmospheric modeling.

PEGA aims to support researchers, students, and scientific institutions in studies related to pollutant emissions and air quality, contributing to scientific efficiency, accessibility, and reproducibility.

![PEGA Interface](exemplos/etapa9.1/inicio.png)

## PEGA Overview

PEGA integrates an interactive web interface, a REST API, and a scientific processing engine developed in Python.

### Main Features

* Data import and validation in CSV, TXT, and XLSX formats.
* Atmospheric emission calculations using the Tier 1 methodology.
* Selection of emission factors by sector, fuel, and pollutant.
* Chemical speciation of atmospheric pollutants.
* Weekly and hourly temporal allocation and annual projection.
* Spatial allocation of emissions across computational grids.
* Visualization of charts and interactive maps.
* Territorial analysis of emissions.
* Data preparation for integration with WRF-Chem.
* Generation of scientific reports and NetCDF files.

![PEGA Dashboard](exemplos/etapa9.1/dashboard.png)


## PEGA Workflow

PEGA's scientific processing follows the workflow below:

```text
              Activity Data
                    │
                    ▼
         Data Import and Validation
                    │
                    ▼
         Emission Calculation ◄── Emission Factors
                    │
                    ▼
           Chemical Speciation
                    │
                    ▼
           Temporal Allocation
                    │
                    ▼
           Spatial Allocation ◄── WRF Grid
                    │
                    ▼
            Scientific Results
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     Charts       PDF         NetCDF
    and Maps     Reports
```

## PEGA Repository Guide

The source code, scientific data, and computational resources are organized into the following directories:

* **[backend](backend/):** REST API and services responsible for the scientific processing of emission inventories.
* **[frontend](frontend/):** web interface, charts, interactive maps, and user interaction.
* **[data](data/):** emission factors, cartographic datasets, and geographical reference data.
* **[docs](docs/):** technical documentation and references for integration with atmospheric models.
* **[exemplos](exemplos/):** examples of results, charts, maps, reports, and software screenshots.
* **[tests](tests/):** automated tests, computational validations, and audits.

### Repository Structure

```text
PEGA/
├── backend/
│   ├── api.py
│   └── services/
│       ├── importacao.py
│       ├── fatores_emissao.py
│       ├── calculos.py
│       ├── especiacao.py
│       ├── temporal.py
│       ├── espacial.py
│       ├── territorio.py
│       ├── mapas.py
│       ├── wrf.py
│       ├── modelagem.py
│       ├── auditoria_wrf.py
│       ├── visualizacoes.py
│       ├── relatorios.py
│       ├── exportacoes.py
│       └── armazenamento.py
├── frontend/
├── data/
├── docs/
├── exemplos/
├── tests/
├── Dockerfile
├── requirements.txt
└── README.md
```

### Scientific Processing Modules

| Module | Responsibility |
| --- | --- |
| `importacao.py` | Data import and validation. |
| `fatores_emissao.py` | Selection and processing of emission factors. |
| `calculos.py` | Atmospheric emission calculations. |
| `especiacao.py` | Allocation among chemical species. |
| `temporal.py` | Temporal allocation of emissions. |
| `espacial.py` | Spatial allocation of emissions across computational grids. |
| `territorio.py` | Territorial analysis of emissions. |
| `mapas.py` | Geographical map processing. |
| `wrf.py` | WRF domain processing. |
| `modelagem.py` | Data preparation for atmospheric modeling. |
| `auditoria_wrf.py` | Auditing of WRF files and domains. |
| `visualizacoes.py` | Generation of scientific charts. |
| `relatorios.py` | Generation of scientific reports. |
| `exportacoes.py` | Export of processing results. |
| `armazenamento.py` | Management of processed data. |

## PEGA Input Data

PEGA uses activity data from emission sources to calculate atmospheric emissions.

Files can be uploaded in CSV, TXT, or XLSX formats, containing the following columns:

| Column | Description | Unit |
| --- | --- | --- |
| `ID` | Emission source identifier | Text |
| `Fuel_type` | Fuel type | Text |
| `Granted_power_MW` | Authorized power capacity | MW |
| `latitude` | Source latitude | Decimal degrees |
| `longitude` | Source longitude | Decimal degrees |
| `year` | Reference year | YYYY |
| `Fuel_consumed_plant_GJ` | Fuel consumption | GJ |

### Input Data Example

```csv
ID,Fuel_type,Granted_power_MW,latitude,longitude,year,Fuel_consumed_plant_GJ
1,Biomass_thermal,12,-15.00,-49.00,2017,10000
2,Biomass_thermal,8,-10.00,-45.00,2017,8000
3,Biomass_thermal,20,-18.00,-55.00,2017,15000
```

The data above are fictional and intended exclusively for demonstrating the software.

After importing the data, PEGA identifies the columns, validates the records, and provides the parameters required for inventory configuration.

![Inventory Configuration](exemplos/etapa9.1/configuracao.png)


## Scientific Methodology

### 1. Emission Calculation

PEGA uses the Tier 1 methodology to estimate atmospheric emissions based on activity data and emission factors.

> **Eᵢ,ₚ = Aᵢ × FEₚ**

Where:

* **Eᵢ,ₚ:** pollutant emissions from the emission source.
* **Aᵢ:** fuel consumption in GJ.
* **FEₚ:** emission factor in g/GJ.

The result is expressed in grams when these units are used.

The implementation covers sector **1.A.1.a — Public Electricity and Heat Production**.

#### Black Carbon (BC)

When the black carbon emission factor is expressed as a percentage of PM2.5 emissions:

> **E(BC) = E(PM₂.₅) × (FE(BC) / 100)**

### 2. Chemical Speciation

Chemical speciation distributes the emissions of certain pollutants among different chemical species.

> **Eₛ = Eₚ × fₚ,ₛ**

Where:

* **Eₛ:** emissions of the chemical species.
* **Eₚ:** emissions of the original pollutant.
* **fₚ,ₛ:** chemical speciation fraction.

The main pollutant groups covered are PM2.5, SOx, NOx, and NMVOC.

![Chemical Speciation](exemplos/figura-especies-PM2.5-sintetico.png)

### 3. Temporal Allocation

Temporal allocation represents the variation in emissions throughout the days of the week and the hours of the day.

> **E(d,h) = E × P(d) × P(h)**

Where:

* **E:** reference emissions.
* **P(d):** fraction corresponding to the day of the week.
* **P(h):** fraction corresponding to the hour of the day.

The combination of weekly and hourly profiles results in 168 temporal positions. The annual projection takes into account the calendar of the reference year.

| Weekly Profile | Hourly Profile |
| --- | --- |
| ![Weekly](exemplos/figura-semanal-PM2.5-sintetico.png) | ![Hourly](exemplos/figura-horario-PM2.5-sintetico.png) |

### 4. Spatial Allocation

Spatial allocation associates emission sources with the cells of a computational grid using their geographical coordinates.

> **E(c,p,d,h) = Σ E(i,p,d,h), for i ∈ c**

Emissions from sources belonging to the same cell are summed, enabling the spatial representation of pollutants.

![Location of PM2.5 Emission Sources](exemplos/pm25-fontes-sinteticas.png)

### 5. WRF-Chem Integration

PEGA provides features designed to prepare emission inventories for integration with WRF-Chem (Weather Research and Forecasting Model coupled with Chemistry).

The processing includes:

* Reading and identification of the WRF domain.
* Allocation of emissions across the computational grid.
* Generation of intermediate NetCDF files.
* Organization of metadata and diagnostics.
* Auditing of WRF-related files.

The use of these files in simulations depends on the compatibility of units, dimensions, chemical species, and atmospheric model configurations.

### Territorial Analysis

PEGA enables the analysis of the geographical distribution of emissions and their concentration by Brazilian federative unit.

![Distribution of Emissions by State](exemplos/pm25-ufs-sintetico.png)

*Demonstration example generated using synthetic data.*

## Scientific Results and Export

PEGA provides charts, interactive maps, tables, and reports for the analysis of emission inventories.

The results can be exported in the following formats:

| Format | Application |
| --- | --- |
| CSV | Tables and emission inventories. |
| PNG | Scientific charts and maps. |
| PDF | Scientific reports. |
| NetCDF | Multidimensional emission data. |
| JSON | Processing metadata. |
| ZIP | Collection of exported results. |

![Export Center — Inventory and Emissions](exemplos/etapa9.1/exportacoes-resumo.png)

*Demonstration excerpt of the inventory export options.*

## Technologies

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### Scientific Libraries and Frameworks

| Technology | Application |
| --- | --- |
| [FastAPI](https://fastapi.tiangolo.com/) | REST API development. |
| [Uvicorn](https://www.uvicorn.org/) | Application server. |
| [Pandas](https://pandas.pydata.org/) | Tabular data manipulation. |
| [NumPy](https://numpy.org/) | Numerical processing. |
| [Matplotlib](https://matplotlib.org/) | Scientific visualizations. |
| [OpenPyXL](https://openpyxl.readthedocs.io/) | Reading Excel files. |
| [Shapely](https://shapely.readthedocs.io/) | Geometric processing. |
| [PyProj](https://pyproj4.github.io/pyproj/) | Geographical projections and coordinates. |
| [NetCDF4](https://unidata.github.io/netcdf4-python/) | Scientific file processing. |

### Infrastructure

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Development Team

PEGA is developed within the O₃ Mover Project, integrating knowledge of scientific computing, software development, and atmospheric sciences.

| Team Member | Area of Expertise |
| --- | --- |
| [João Pedro Magri](https://jpmagri-07.github.io/meu-site/) | Software Developer |
| Sergio Ibarra Espinosa | Scientific Research |
| Iara da Silva | Scientific Analysis |

## Other Online Resources

* [PEGA — Scientific Software](https://pega.projetoozoniomover.org/)
* [O₃ Mover Project](https://projetoozoniomover.org/)

## Scientific Disclaimer

PEGA is intended for the preparation of emission inventories and the development of scientific studies.

The quality of the results depends on the representativeness of the activity data, emission factors, and scientific profiles used.

Emission estimates do not directly represent atmospheric concentrations. The simulation of pollutant transport, dispersion, and chemical transformations is performed by external atmospheric models.

---

**PEGA — Pollution, Emissions, and Gases in the Atmosphere**

O₃ Mover Project | 2026
