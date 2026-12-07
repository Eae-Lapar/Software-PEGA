---
title: 'PEGA: An open-source framework for atmospheric emission inventory processing and air quality modeling'

tags:
  - software development
  - atmospheric emissions
  - emission inventories
  - air quality modeling
  - geospatial data processing
  - WRF

authors:
  - name: João Pedro Magri Martins
    orcid: 0000-0000-0000-0000
    affiliation: 1

  - name: Iara da Silva
    orcid: 0000-0003-1306-5906
    affiliation: 1

  - name: Sergio Ibarra
    orcid: 0000-0002-3162-1905
    affiliation: 2

affiliations:
  - name: Institution Name, Londrina, Paraná, Brazil
    index: 1

  - name: Institute of Astronomy, Geophysics and Atmospheric Sciences (IAG), University of São Paulo (USP), São Paulo, Brazil
    index: 2

date: -- December ----
bibliography: paper.bib
---


# Summary

O PEGA (Pollution, Emissions and Gases in the Atmosphere) é um software científico de código aberto desenvolvido para a estimativa e o processamento de inventários de emissões atmosféricas, com o objetivo de apoiar pesquisas relacionadas à qualidade do ar e à modelagem atmosférica.

A ferramenta contempla o cálculo de emissões de poluentes provenientes de diferentes fontes emissoras, a especiação química e a distribuição espacial e temporal das emissões. Esses procedimentos permitem caracterizar a composição química, a localização geográfica e a variabilidade temporal dos poluentes emitidos.

Por meio de uma interface web, o PEGA possibilita a configuração dos parâmetros científicos, a execução dos procedimentos de processamento e a visualização dos resultados. Os produtos gerados podem ser exportados em diferentes formatos, permitindo sua utilização em análises ambientais e em etapas posteriores de preparação de dados para modelos atmosféricos. O software reúne, em um único ambiente computacional, procedimentos necessários à elaboração e ao processamento de inventários de emissões.


# Statement of need

Os inventários de emissões atmosféricas constituem uma importante fonte de informação para a compreensão dos processos de transporte e transformação de poluentes, a avaliação da qualidade do ar e a investigação dos impactos ambientais associados às atividades humanas. Entretanto, sua elaboração requer a integração de informações provenientes de diferentes fontes, frequentemente caracterizadas por formatos, unidades de medida, classificações e resoluções distintas.

A estimativa das emissões depende da associação entre dados de atividade e fatores de emissão representativos das características das fontes emissoras. Além disso, a utilização dessas informações em simulações atmosféricas exige procedimentos de adequação às escalas espaciais e temporais e aos mecanismos químicos adotados pelos modelos.

A execução dessas etapas pode demandar conhecimentos especializados em programação, geoprocessamento e ciências atmosféricas. Quando realizadas por meio de scripts independentes ou procedimentos manuais, a organização dos parâmetros, a rastreabilidade das transformações e a reprodução dos resultados podem se tornar particularmente complexas.

O desenvolvimento do PEGA foi motivado pela necessidade de sistematizar esse fluxo de trabalho, oferecendo um ambiente computacional no qual pesquisadores possam executar procedimentos científicos sem a necessidade de implementar individualmente cada etapa de processamento. A ferramenta busca atender estudantes, pesquisadores e profissionais das ciências atmosféricas e ambientais, incluindo usuários com diferentes níveis de experiência em programação, preservando a possibilidade de inspeção e adaptação dos métodos empregados.


# State of the field

O processamento de inventários de emissões atmosféricas é contemplado por diferentes ferramentas computacionais, desenvolvidas para atender a requisitos específicos de estimativa, representação e preparação de dados destinados à modelagem da qualidade do ar.

Entre as ferramentas existentes, destaca-se o Sparse Matrix Operator Kernel Emissions (SMOKE), destinado ao processamento de inventários de emissões para aplicações em modelos de qualidade do ar. O High-Elective Resolution Modelling Emission System (HERMESv3) contempla procedimentos de estimativa e processamento de emissões em diferentes escalas espaciais e temporais.

O Vehicular Emissions Inventory (VEIN), desenvolvido em linguagem R, apresenta uma abordagem direcionada à elaboração de inventários de emissões provenientes do transporte rodoviário. Por sua vez, o PREP-CHEM-SRC é destinado à preparação de dados de emissões de diferentes fontes para utilização em modelos atmosféricos.

Embora essas ferramentas compartilhem objetivos relacionados ao processamento de emissões, seus escopos científicos, requisitos de entrada, metodologias e formas de interação com o usuário variam conforme as aplicações para as quais foram desenvolvidas.

Nesse cenário, o PEGA apresenta uma abordagem que reúne a estimativa de emissões a partir de dados de atividade, o processamento científico e a análise dos resultados em uma interface web integrada. Seu desenvolvimento está associado à continuidade de uma implementação científica anteriormente desenvolvida em R, cuja modernização busca preservar os procedimentos metodológicos existentes e estabelecer uma base computacional adequada à evolução do projeto.

O PEGA não pretende substituir ferramentas especializadas, mas oferecer uma alternativa de processamento orientada às necessidades científicas que motivaram seu desenvolvimento, permitindo a configuração dos parâmetros e a integração dos resultados com outros fluxos de trabalho de pesquisa atmosférica.


# Software design

O PEGA foi originalmente desenvolvido em linguagem R, utilizando o framework Shiny, e posteriormente reestruturado para uma arquitetura baseada em Python e FastAPI. Essa modernização foi orientada pela separação entre a interface do usuário e o núcleo de processamento científico, permitindo organizar as responsabilidades dos componentes e facilitar a manutenção e a extensão do software.

A arquitetura é composta por módulos responsáveis pela importação e validação dos dados, configuração dos parâmetros, cálculo das emissões, processamento científico e geração dos produtos finais. Essa organização permite que procedimentos específicos sejam desenvolvidos e modificados sem exigir alterações generalizadas nos demais componentes.

O fluxo de processamento inicia-se com a importação de arquivos nos formatos CSV, TXT ou XLSX, contendo informações sobre as fontes emissoras, como localização geográfica, tipo e consumo de combustível, potência instalada e período de referência. A estimativa das emissões é realizada mediante a aplicação de fatores de emissão associados às características das atividades e dos combustíveis, considerando as unidades e os parâmetros estabelecidos pela metodologia adotada.

A partir das massas estimadas, módulos complementares permitem executar diferentes procedimentos científicos. A especiação química utiliza perfis de distribuição para desagregar as emissões de poluentes em espécies químicas, possibilitando a verificação do balanço de massa. A distribuição temporal emprega perfis horários, semanais e combinados para representar a variabilidade das emissões ao longo do tempo.

O processamento geoespacial considera a localização das fontes emissoras e os respectivos sistemas de referência de coordenadas, permitindo associar as emissões a unidades territoriais ou agregá-las em células de grades computacionais.

Para aplicações relacionadas ao modelo Weather Research and Forecasting (WRF), o PEGA utiliza informações de domínio provenientes de arquivos `wrfinput`, permitindo a agregação das emissões em grades com projeção Lambert. As massas distribuídas podem ser armazenadas em arquivos NetCDF intermediários, destinados a etapas posteriores de preparação de dados para modelos de química atmosférica. Esses arquivos não correspondem diretamente aos arquivos finais `wrfchemi`.

A implementação utiliza Pandas e NumPy para manipulação tabular e processamento numérico, Shapely e PyProj para operações geoespaciais e transformação de coordenadas, e NetCDF4 para armazenamento de dados multidimensionais. A utilização dessas bibliotecas permite incorporar operações computacionais consolidadas ao núcleo científico do software.

Os resultados são disponibilizados por meio de tabelas, gráficos, mapas interativos e arquivos exportáveis. A comunicação entre a interface web e a API permite configurar e executar os módulos de processamento de acordo com os objetivos de cada análise.


# Research impact statement

A trajetória científica do PEGA está relacionada ao desenvolvimento de procedimentos computacionais destinados à elaboração de inventários de emissões atmosféricas. A implementação original em R estabeleceu a base metodológica do projeto, cuja continuidade na versão em Python possibilita a preservação e a evolução dos recursos desenvolvidos.

No contexto do Projeto Ozônio MOVER, o PEGA está associado à preparação e à análise de informações sobre emissões atmosféricas, com aplicações em investigações relacionadas à qualidade do ar e aos processos de formação de ozônio troposférico. Os produtos gerados pela ferramenta podem subsidiar análises da distribuição de poluentes e fornecer informações para etapas posteriores de modelagem atmosférica.

A divulgação do software em eventos científicos contribui para apresentar sua metodologia à comunidade acadêmica e estabelecer oportunidades de intercâmbio entre pesquisadores das áreas de ciências atmosféricas, ambientais e computacionais.

A disponibilização do código-fonte e da documentação técnica permite examinar os procedimentos implementados, identificar os parâmetros utilizados e reproduzir os fluxos de processamento. Esses recursos também estabelecem condições para avaliações independentes, contribuições externas e futuras aplicações em diferentes contextos de pesquisa.

Como etapa complementar de avaliação científica, prevê-se a comparação quantitativa entre as implementações em R e Python, utilizando conjuntos equivalentes de dados e parâmetros de processamento. Essa avaliação deverá considerar as massas de emissões estimadas, os resultados da especiação química e das distribuições espaciais e temporais, permitindo investigar a consistência numérica entre as versões e identificar eventuais diferenças metodológicas ou computacionais.

A continuidade do desenvolvimento do PEGA busca consolidar uma ferramenta científica aberta, passível de avaliação, adaptação e ampliação pela comunidade de pesquisa.

# AI usage disclosure

# Acknowledgements

# References

PEGA uses NumPy [@harris2020numpy] for numerical
operations and atmospheric emission calculations.
