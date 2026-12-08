# Project 11: Estimating crude oil density conversion factors from international trade data
🚧 Coming Soon



# [Project 10: Text mining analysis of 27 Years of World Energy Outlook executive summaries (2026)](https://seydoudia.github.io/ml_energy/sdia_prj10_executive_summary_analysis.html) 
Speeches, reports and forecasts come and go, but it is often the words themselves that leave the most lasting impression. In this project, we analyse the evolution of the language used in 27 years of World Energy Outlook (WEO) Executive Summaries (1999-2026), one of the most influential publications in the global energy sector. Using text-mining techniques such as word-frequency analysis, CountVectorizer and TF-IDF, we examine how the vocabulary of the WEO has changed over time and how major events have shaped the narrative surrounding future energy systems. The results show that while traditional themes such as oil supply, fossil fuels and resource availability remain central throughout the period, new topics including clean energy, electrification and energy security have become increasingly prominent, reflecting the evolving priorities of the global energy landscape
By tracking the rise and decline of words and themes across nearly three decades of WEO publications, this analysis provides a unique perspective on how energy priorities have evolved and how the language used to describe the future of energy has adapted to a rapidly changing world.

# [Project 9: Estimate petroleum coke refinery yield based on crude throughput, atmospheric distillation capacity and coking unit size (2026)](https://seydoudia.github.io/ml_energy/sdia_prj9_petroleum_coke_output_blog.html)
In this project we explore the possibility to model very simply yearly petroleum coke output at country level based solely on yearly crude throughput, atmospheric distillation capacity and coking unit size. The data is based on official refinery gross output available in the International Energy Agency's Oil Information database and refinery data collected from a combination of official and secondary sources. For confidentiality purposes, the data has been anonymised and a random digit is associated to each country. Linear regression is often the simplest and most effective starting point; resorting to complex statistical models or machine learning ones is usually overkill, demanding heavy computation, extensive training, and maintenance for such an application. 

# [Project 8: How is road diesel reported in international energy statistics (2025)](https://seydoudia.github.io/ml_energy/Road_diesel_study_output_blog.html)
In this note we explore how road diesel is reported within the oil information dataset published by the International Energy Agency. Our focus is on understanding the approaches countries use to report road diesel demand, viewed through the lens of energy statistics. In this work we are looking at 2023 road diesel demand data and presenting the definitions of diesel products according to international energy statistics in OECD countries as well the economic sectors for which road diesel demand is reported. This data is reported through annual questionnaires and directly reported to the IEA by statistical authorities within reporting countries.

# [Project 7: Building S&P500 portfolios with decreasing carbon footprints (2022)](https://github.com/seydoudia/portfolio_optimization)

In this project, we analyze different asset management strategies as well as KPIs to compare them. The project simulates investment strategies throughout the duration of 20 years with models such as Equally Weighted, Global Minimum Variance, Max Decorrelation, Max Diversification Maximum Sharpe Ratio.
The assets are initially selected by taking into account the 5 best assets with the lowest carbon footprint from each of the 10 sectors of the S&P500. For each optimization strategy, the objective functions are penalized by each asset's carbon footprint. The result are then analyzed with KPIs including : Return, Volatility, Information Ratio, Diversification Index, Sharpe Ratio, Tracking Error, Excess Return.
*The entire project was developed from scratch and conducted in French. The report notebook can be found in the code folder under the name of [RAPPORT_DIA_MILADINOVA_PROJET_FINANCE.ipynb](https://github.com/seydoudia/portfolio_optimization/blob/main/CODE/RAPPORT_DIA_MILADINOVA_PROJET_FINANCE.ipynb)
This project was conducted during the Msc. in Energy Systems Optimization of Mines Paris in collaboration with [Ms. Simona MILADINOVA](https://www.linkedin.com/in/simona-miladinova-839b8a17a/) and [Mr. Seydou DIA](https://seydoudia.github.io/Data-Science-portfolio/) under the supervising of [Mr. MARTELLINI](https://www.edhec.edu/fr/corps-professoral-et-chercheurs/martellini-lionel-phd), Head of  EDHEC Risk-Institute, as part of the Sustainable Finance course.*


# [Project 6: Modelling electricity markets : Study of the benefits of interconnections on prices (2022)](https://nbviewer.org/github/seydoudia/ml_energy/blob/master/sdia_prj6_coupled_markets.ipynb) 

if link doesn't work, click [HERE](https://github.com/seydoudia/ml_energy/blob/master/sdia_prj6_coupled_markets.ipynb) to access project<br><br>
In this work we study an optimization model of electricity coupled markets that maximizes welfare. The goal of the project is to analyze the impact of interconnections on electricity prices. We first conduct the study with 3 price zones each containing 100 offers and buyers. We then extend the model to a 35 zones problem. The two indicators analyzed are congestion rent and price convergence. *This project was conducted during the Msc. in Energy Systems Optimization of Mines ParisTech in collaboration with [Ms. Simona MILADINOVA](https://www.linkedin.com/in/simona-miladinova-839b8a17a/) and under the supervising of Mr. [Jean-Paul MARMORAT](https://www.minesparis.psl.eu/Services/Annuaire/jean-paul-marmorat), research director at Mines ParisTech*. 

* [Slides](https://github.com/seydoudia/ml_energy/blob/master/sdia_prj6_coupled_markets.pptx) *IN FRENCH* <br>
**Slides contain dynamic plots. Please download them in pptx otherwise you won't be able to visualize the results.**

# [Research Work 3: Dynamic Pricing of Electricity: interest & limits (2022)](https://github.com/seydoudia/ml_energy/blob/master/sdia_electricity_dynamic_pricing.pdf)
*PAPER IN FRENCH*

In this work we study the relevance on dynamic pricing in which small consumers would be exposed to variable electricity price. The price structures analysed in our document range from Time-of-Use and Peak-Time-Rebates to Increasing-Block-Tariff-Rate and Critical Peak Pricing as well as Real-Time Pricing. We study experiments that have been conducted in Spain, Ethiopia, Norvegia, France and the US, to assess the interests and limits of these pricing method. *This project was conducted during the Msc. in Energy Systems Optimization of Mines ParisTech in collaboration with Ms. [Simona MILADINOVA](https://fr.linkedin.com/in/simona-miladinova-839b8a17a/fr) It is the result of a 4 months project as part of the energy economics course taught by [J. PERCEBOIS](https://fr.wikipedia.org/wiki/Jacques_Percebois), director of the  Centre de recherche en économie et droit de l'énergie (CREDEN), and [F. MIRABEL](https://fr.linkedin.com/in/fran%C3%A7ois-mirabel-65b13626), dean of the faculty of economics of Montpellier, France.* 

**Key take aways** :
* Variable pricing can send strong price signals and incentive to load shifting
* Reflecting the real price of electricity can help investments in renwables energies, storage systems and avoid additional capacity deployment
* Real-Time-Pricing transfers all the risk to small consumers and exposes them to very high prices
* Methods such as CPP and VPP are a good compromise between consumers and electricty providers to minimize price risk and secure solvency of suppliers


# [Project 5: Development of a MILP to optimize the operational cost of power generation assets (2021)](https://nbviewer.org/github/seydoudia/ml_energy/blob/master/sdia_milp_prj5.ipynb)

if link doesn't work, click [HERE](https://github.com/seydoudia/ml_energy/blob/master/sdia_prj5_milp.ipynb) to access project<br>
<br>
Optimal planning and operation of a power generation fleet consists in deciding on the operating schedule of the generation units to meet the forecasted load over a given time horizon, taking into account the technical constraints that govern the operation of the units while minimizing operating costs. In this project we study the development of a Mixed-Integer-Linear-Programming (MILP) model to optimize the management of 27 thermal power plants and 2 hydroelectric plants to meet a specific demand at an hourly timestep. We present the entire model as well as the code developed in python.<br>
*This project was conducted during the Msc. in Energy Systems Optimization of Mines ParisTech in collaboration with Ms. [Simona MILADINOVA](https://fr.linkedin.com/in/simona-miladinova-839b8a17a/fr) and under the supervising of Ms. [Sophie DEMASSEY](http://sofdem.github.io/), associate professor at **Mines ParisTech**. This work resulted in a detailed report that is not presented in the notebook.*

# [Project 4: Forecasting Monthly Energy Consumption in Siberia (2021)](https://nbviewer.jupyter.org/github/seydoudia/ml_energy/blob/master/sdia_prj3_siberia_forecasting_nb1.ipynb)

**Project Goals** <br> Perform time series forecasting with:
* [SARIMA - Seasonal Autoregression Integrated Moving Average](https://nbviewer.jupyter.org/github/seydoudia/ml_energy/blob/master/sdia_prj3_siberia_forecasting_nb1.ipynb)


# [Project 3: Exploratory Data Analysis of 50 hard drives available storage to prevent saturation (2021)](https://nbviewer.jupyter.org/github/seydoudia/ml_energy/blob/master/sdia_prj_infologic.ipynb)
In the era of big data, where the benefits of data are too often emphasized, we often forget the issue of storage.  With 1 million trillion Kbytes of data generated every day, we need to be able to size storage systems adapted to our needs and avoid saturation while limiting the resources used. In this project, we are exploring the availability rates of 50 different hard disks to study their evolution and establish the best models to provide information on their saturation date.<br> *This study was conducted by [Ms. Simona Miladinova](https://www.linkedin.com/in/simona-miladinova-839b8a17a/) and myself as part of the CIX research program of INSA Lyon in collaboration with the company [INFOLOGIC](https://www.infologic-copilote.fr/), which distributes an ERP software for the food industry and provided us with their data.
It was carried out under the direction of [Mr. Mehdi Kaytoue](https://fr.linkedin.com/in/mehdikaytoue) and [Mr. Anes Bendimerad](https://fr.linkedin.com/in/anes-bendimerad-90670265), both members of the R&D section of INFOLOGIC.*
 

# [Project 2: Predicting the energy output of a power plant with multiple linear regressions (2020)](https://nbviewer.jupyter.org/github/seydoudia/ml_energy/blob/master/sdia_prj2_pp_pred.ipynb)
if link doesn't work, click [HERE](https://github.com/seydoudia/ml_energy/blob/master/sdia_prj2_pp_pred.ipynb) to access project<br>

**Project Achievements**
* Built two multiple linear regression models with both Scikit-Learn and Stats Model
* Verified linear regression assumptions (linearity, residual mean of 0, homoscedasticity, abscence of residual correlation etc.)
* Analysed multi-collinearity in features using variance inflation factor method
* Tested homoscedasticity hypothesis with Breusch-Pagan test


# [Project 1: Identifying a household's energy fingerprint with KMeans clustering (2020)](https://nbviewer.jupyter.org/github/seydoudia/ml_energy/blob/master/sdia_prj1_cluster_household.ipynb)
if link doesn't work, click [HERE](https://github.com/seydoudia/ml_energy/blob/master/sdia_prj1_cluster_household.ipynb) to access project

**Project Achievements**
* Processed 4 year historical data from an electric meter at a 1 minute timestep
* Used KMeans algorithm in order to identify electricity usage profiles of a household
* Found optimal number of centeroids with silhouette method
* Validating results with t-SNE dimensionality reduction


# [Research Work 2: Big Data at the service of socio-economic development in poor countries (2019)](https://github.com/seydoudia/ml_energy/blob/master/Big_Data_SDG.pdf) 
*PAPER IN FRENCH*

**Abstract**<br>
We often hear about Big Data and AI as technologies for maximizing corporate profit or for mass surveillance. But who would have thought that these new tools could be useful for the socio-economic development of developing countries. This is what this research paper is trying to achieve by exploring how machine learning and data science can contribute to the development of poor and developing countries or prevent humanitarian crisis situations.<br>*This work was carried out as part of INSA Lyon's Personal Project in Humanity (PPH).*

# [Research Work 1: Study of a Neural Network for image classification of the MNIST database (2019)](https://github.com/seydoudia/ml_energy/blob/master/B15_DIA_MILADINOVA.pdf)
*PAPER IN FRENCH*

**Project Achievements**
* Analysed a neural network developed in MATLAB and C++
* Performed a comparative study of the performances of both programming languages
* Used Stochastic Gradient descent and mini-batch method
* Studied optimal number of layers and node to perform classification<br>*This work was carried out as part of INSA Lyon's CLANU Project in collaboration with Ms. Simona MILADINOVA([Linkedin](https://www.linkedin.com/in/simona-miladinova-839b8a17a/)).* 

___
___
# About Me
**Seydou DIA**

![profile picture](https://raw.githubusercontent.com/seydoudia/Data-Science-portfolio/master/no_bg.png "profile pic") <br>
**Combining a passion for energy with a strong quantitative background, I enjoy making energy information more accessible and easier to explore.
Currently working at the International Energy Agency (IEA), I contribute to making energy data and analysis more accessible, consistent and easier to use. My work spans the full range of energy systems and markets, from oil, natural gas and coal to electricity, renewables and emerging energy technologies.
I hold an engineering degree from INSA Lyon and a postgraduate degree from Mines Paris. My background combines engineering, data analytics, operations research and energy economics, including the financial assessment of energy projects.
This portfolio brings together selected projects and analyses exploring energy-related questions through data, modelling and quantitative methods.**


# Contact
[Linkedin](https://www.linkedin.com/in/seydou-dia-325b04139/)<br>
[Github](https://github.com/seydoudia)<br>
Email: seydou.dia@iea.org<br>
