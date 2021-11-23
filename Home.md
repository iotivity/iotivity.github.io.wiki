# Introduction
based on minimal mistakes:

https://mmistakes.github.io/minimal-mistakes/docs/configuration/

# new pages

* new pages should be added to the folder _pages
* in mark down
```text

---
permalink: /gs_docker/              <--- the relative url of the page
title: "Containerized Iotivity"     <--- the title
overview: false
layout: single

sidebar:                            
  nav: "doc_nav"                    <--- side bar navigation (left side)

toc: true                           <--- toc navigation (right side)
toc_label: "Table of Contents"
toc_icon: "cog"
toc_sticky : true
---
```
# Images
images to be added to the /assets/images folder
will have the relative url /asset/images/xxx.png

# Navigation
navigation is done via _data/navigation.yml

* main home page navigation (top bar)
* all others are side bar navigations


