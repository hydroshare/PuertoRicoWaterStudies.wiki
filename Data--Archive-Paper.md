**Nature Scientific Data Paper Outline**

Nature Scientific Data target: Scientific Data primarily publishes Data Descriptors, a new type of publication that provides detailed descriptions of research datasets, including the methods used to collect the data and technical analyses supporting the quality of the measurements. Data Descriptors focus on helping others reuse data, rather than testing hypotheses, or presenting new interpretations, methods or in-depth analyses.  Scientific Data also welcomes submissions describing analyses or meta-analyses of existing data, and original articles on systems, technologies and techniques that advance data sharing and reuse to support reproducible research.

**Title: Building cyberinfrastructure for preventing drinking water disasters: an experiment with advanced data sharing after Hurricane Maria in Puerto Rico**
[ original article on systems, technologies and techniques that advance data sharing and reuse to support reproducible research ]

**Introduction:**  
Goal is to publish a RAPID data archive after a hurricane.  Describe need for environmental and drinking water samples in order for health researchers to study hurricane impacts on water-related health issues due to water contamination.    Can we use a community repository to archive data? What tools were needed that we did not anticipate?  (Data sharing agreement, pre-arranged agreements for local researcher to be included in the RAPID project, re-distribution plan for results to be designed for public sharing, community, and household distribution).  How did the effort make additional analysis possible?  What other support was needed ? (CECIA relationships, CUAHSI, HydroShare, 2017 Hurricane archive, NSF Pires, VT lab etc. others?)  Paragraphs: Background on need, data sharing, reuse, and reproducible research. 
 
**Methods:** 
Describe the framework and data models for publication: CI & data science methods for archiving followed by methods for collecting CZO, drinking water campaign, and health researcher needs.  [short compressed versions of what appears in full papers for each]
 
**Results:**  Three specific examples (may include mild integration), and one synthesis example that attempts to put a bit of everything into an example analysis.  

_PhD in Env Eng. paper example_ -- Collect Field Data -Analyze-Publish Workflow 1: lab to sequencing repository publication - need general description but we RAPID CI will not change. (Background on existing publication process + new process for Ishi/Ben work) -

_PhD in Biomed informatics paper example_ discuss design and qualitiative data for archive users

_Environmental data pubication and analysis synthesis example_  HIS plus ODM2 plus HydroShare from CZO data

_Synthesis paper example_ --Collect Published Data- Collect New Data -Analyze-Publish Workflow 4:  get data from DNA repo or other datasets into analysis software environment to work with other RAPID data and source area (Background on CECIA collaborations + new process for synthesizing over multiple field campaigns for RAPID and multi-event or cumulative analysis).  Data inputs to Analysis example:  Water quality (Mother ship) data ODM2 sql lite database, Bring in Qiita data
Bring in source area data, climate data?, Do analysis for data products listed. 
 
**Discussion:**
Describe how these steps enhance our ability to analyze data and expand to multiple dimensions.  How do we learn from this disaster to prepare for the future? Especially with proof of concept for spatial analysis.  - source area + WQ data design for VT crew to give feedback.  Map of six inlets, source watershed drainage area, known contaminant sources, drainage area aggregated water quality. 
What’s new: import data from DNA repo to a Jupyter Notebook for analysis with source area and other WQ data.  Standards. 
 
**Conclusions:**
RAPIDs and post-disaster researchers working together is hard work, but cyberinfrastructure that supports standardization, machine and human readability, and protects privacy has worked to promote sharing and FAIR and made new scientific analyses possible (what are these?).  Amber, Jeff, Christina - get the data all in one place. CECIA + VT crew- demonstrate usability of the data with expanded analysis.  The resulting infrastructure and system (standards, agreements, logistics) reduces uncertainty related to data sharing and publication, in support of spending more efforts on 1) advanced spatio-temporal analysis and 2) supporting communities taking actions based on the new shared knowledge.

# Scope of Distribution 
Clarifications on the project proposal outline the scope of communities, repositories, and data distribution for which we are designing cyberinfrastructure: See [PuertoRicoWaterStudies/OAC - 1810886 RAPID COLLABORATIVE RESEARCH Bandaragoda Proposal Clarifications.pdf](https://github.com/hydroshare/PuertoRicoWaterStudies/blob/master/OAC%20-%201810886%20RAPID%20COLLABORATIVE%20RESEARCH%20Bandaragoda%20Proposal%20Clarifications.pdf)

# Types of Data
 
This project compiles, documents and archives drinking water quality sample data with relevant associated environmental datasets, metadata, and contextual datasets from Hurricane Maria.  Development of the required data storage and integration techniques, and processing methods/algorithms for enabling access to and reuse of the data by interested users is part of the intellectual contribution of this project. Development efforts on this project will be devoted to meeting these goals. The following are the types of data that are assembled:
 
1.    Critical Zone Observatory (CZO) Data will include environmental data related to Hurricane Maria, including meteorological data, precipitation, stream sensor and chemistry data, soil sensor data, and cloud monitoring data (ceilometer and cloud camera data) – as available given that some sensors were damaged or destroyed during the hurricane.
2.   Agreements. Data Sharing Agreements.  Health Data Agreements  Data-use partnerships, memorandums of understanding and research agreements between hospital and healthcare clinics to share de-identified data in a HIPAA-compliant manner.   
3.    Drinking Water Sample Data includes analytical results from water quality samples collected as part of this project from public drinking water sources. Analytical results will include laboratory analyses for waterborne pathogens and inorganics parameters.  All derived data, including analytical results, metadata, and the methods employed to collect the data will strictly adhere to standard methods for water analysis and the standards outlined by the Genomic Standards Consortium and/or Standard Methods for Examination of Water and Wastewater.   Original notebooks will be retained in a secure location in the Edwards’ lab. 
4.    Geospatial Data includes roads and road closure information, Safe Drinking Water Information System point locations of Community and Public Water Systems, locations of 69 hospitals in Puerto Rico, mudslide locations and landslide hazards obtained from the USGS, and storm deforestation rasters generated from satellite data. An effort will be taken to acquire information about electrical power availability in relation to hospitals and drinking water treatment and distribution systems, it is unknown at this time if these data may become available. Population health data publicly available from the Institute for Health Metrics and Evaluation (IHME) will be used at the highest resolution available (5 x 5 km) to map the Local Burden of Disease for Puerto Rico. 
5.    Satellite Data includes NOAA satellite imagery, Landsat 8, WorldView-2 imagery, Digital Globe Satellite Imagery, and imagery from the National Weather Service. These data will also include night lights and storm path.

# Research Products  (Work in Progress)

List for HydroShare

**HydroShare resources for the Luquillo CZO Sensor database**
* [ODM2 SQLite version of database on Hydroshare](https://www.hydroshare.org/resource/e049f19dc8ba46c98754711da2ab6030/) 
* [JupyterNotebook describing how to connect to the Hydroshare hosted version of the Luquillo CZO Sensor database.](https://www.hydroshare.org/resource/8d650d4645b3470cb28eb6bb4fbe710f/) 
* [JupyterNotebook for browsing the Luquillo CZO Sensor database](https://www.hydroshare.org/resource/9a92fd449d5341b89fdc248e1bf17083/) 
* [JupyterNotebook for interacting with Water One Flow web services](https://www.hydroshare.org/resource/d348d2d35f0e47d4a0e696e12196466b/)
* USGS Data from the [National Water Information can be found at this link](https://waterdata.usgs.gov/pr/nwis/rt), with a ‘Story Notebook’, a [Jupyter Notebook for researchers to interactively access LCZO and USGS data](https://www.hydroshare.org/resource/2fd6d9d2ca16423db921f5c36fcbb073/)

**ArcGIS Online Story Map**
* [Hurricane Maria in Puerto Rico 2017 Story Map](https://cuahsi.maps.arcgis.com/apps/MapSeries/index.html?appid=972615792d0144f4aa8e7353190ba940)

 
**Digital Globe remotely sensed imagery** sourced from digital globe has [Open Data for Hurricane Maria Pre-event at this link.](https://www.digitalglobe.com/opendata/hurricane-maria/pre-event) 

* [Post Event data has been processed and is available at this link on Hydroshare](https://www.hydroshare.org/resource/0840d700ba454fb3b301fe9651898293/)
* [Pre Event data is available at this link on Hydroshare](https://www.hydroshare.org/resource/1f4c09bb397b43dda0e60ba81f305dcc/)
 
**NASA GLiHT Data** is Goddard's LiDAR, Hyperspectral and Thermal Mapper ([more info here](https://glihtdata.gsfc.nasa.gov/))

* [GLiHT Imagery for Puerto Rico is available at this link](https://glihtdata.gsfc.nasa.gov/puertorico/index.html)

**Drinking Water Campaign Data Archive:**

Eight individual data products at various Sharing Tiers designed for privacy protection and accessibility. 

1. Tier 1: General region info. Table of all data.  Generic-Public-Anonymous: overview Patillas map on drinking water quality in a paper or public streams; Patillas scale

2. Tier 2a: Utility and household owner: Community specific data used by operators about their utility; community level data distribution. Utility workers. Finer resolution for community feedback. Deliverable: community map for CECIA system training technology tools
   * 6 custom deliverables
   * Public stream data example
   * Source area watershed information; custom watershed scale

3. Tier 2b: Household location specific data with privacy safeguards to protect residents.  Household residents; default is private; they can make data public.
   * 5-10 examples; sharing is controlled by individual data ‘owners’

4. Tier 3: All data all location info. Research team has now. OR Graciela shares with data sharing agreement.  Data archive/Mothership privacy protected versions with personal and geo-location information never made public, but available for research based on data sharing agreement.  Household addresses are kept offline in HIPAA compliant manner by Graciela. 
    * Serialized, standardized tables with code to convert to cross-tabulated tables.

Products: 
Residents -> receive WQ reports
Utilities -> WQ reports and tabulated data
Researchers -> deindentified serialized data

## Other locations where data is available

VT websites

Design-Safe (TBD)

CUAHSI HIS (CZO)

Health researchers

CECIA

 