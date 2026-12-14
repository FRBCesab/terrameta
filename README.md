# terrameta: metadata about spatial datasets relevant for ecologists 

<p align="center">
  <a href="https://quarto.org/">
    <img src="https://img.shields.io/badge/Made%20with-Quarto-blue.svg" alt="Quarto">
  </a>
  <a href="https://choosealicense.com/licenses/gpl-3.0/">
    <img src="https://img.shields.io/badge/License-GPL%20v3-blue.svg" alt="License GPL v3">
  </a>
  <a href="https://doi.org/10.5281/zenodo.25186524">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25186524.svg" alt="DOI:10.5281/zenodo.251865245">
  </a>
</p>

![Summary of terrameta](img/illu.png)

<br>

<p align="center">
  <a href="#content">Content</a> •
  <a href="#contribute">Contribute</a> •
  <a href="#reuse">Reuse</a> •
  <a href="#citation">Citation</a> •
  <a href="#see-also">See also</a>
</p>


<br>

## Content

This folder contains a list of metadata of GIS data that are relevant for ecologists. It can be accessed online at: <https://frbcesab.github.io/terrameta/>  

This list does NOT aim to be complete with all existing GIS data but it is a collection of what have been used recently by groups in [FRB-CESAB](https://www.fondationbiodiversite.fr/en/about-the-foundation/le-cesab/).  

This list does NOT contain biodiversity field observations or traits data. It only register spatial GIS data, mostly as polygons (vector) or grid (raster).  

For each dataset, we register information on 13 fields (optional fields are indicated with *) for each dataset.   


| Field              | Definition                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------ |
| Name               | Name of the database (+ abbreviation in brackets if any)                                                     |
| Variable           | Variable represented. If many, provide a summary                                                             |
| Topic              | Among available topics (defined in Topics sheet), find the most appropriate one                              |
| Spatial extent     | Spatial extent of the dataset. So far three classes (with our FRB-CESAB focus): World, Europe and France     |
| Spatial resolution | Best available resolution. For vector, when available fill in the precision of coordinates                   |
| Time               | For time series, provide the extent and the frequency. <br> When averaging value over a time period, indicate only the middle of the time period. |
| Provider *         | Organization responsible for the data storage or author names of the publication                             |
| Status             | Information related to the license of the dataset. <br> In 5 categories: Open to all / Open to academics / Open to registered users / Restricted / Private |
| url                | main url where the data can be downloaded                                                                    |
| url_2 *            | alternative url where the data can be found (e.g. zenodo repository, r package, ...)                          |
| Citations *        | How to cite the dataset                                                                                      |
| DOI *              | doi of the scientific publication (when available).                                                          |
| View_url *         | url to the online viewer of the data (when available)                                                        |



## Contribute

We warmly welcome all contributions to this collaborative effort. Before adding a new dataset, make sure that it is not in the list. 

If you see mistakes, want to suggest changes, or add a new dataset, please [create an issue](https://github.com/FRBCesab/terrameta/issues/new) on the source repository.


## Reuse

The metadata and the website are licensed under [GPL 3.0](https://choosealicense.com/licenses/gpl-3.0/), unless otherwise noted.


## Citation

> Frelat R (2026) terrameta: metadata about spatial datasets relevant for terrestrial ecologists. URL: <https://frbcesab.github.io/terrameta/> DOI:[10.5281/zenodo.251865245](https://doi.org/10.5281/zenodo.25186524)


## See also

Discover the other materials and R-packages developed by the FRB-CESAB and its partners: <https://frbcesab.github.io/>

<br>
