# GSoC 2019. Creation of new topological rules in gvSIG desktop
### Abstract
The project consists of the creation of three new topological rules in the gvSIG desktop toolbox. These rules are '' Must be disjoint '', "Must not have dangles" and "Must be larger than cluster tolerance" that will help to verify the integrity of the spatial information, validate the representations and correct possible errors of the point, linear and poligonal geometries. Definitely, ensure the quality of geographic data with open source software.
### Table of Contents
* Project proposal
  * Brief Description of the idea
  * State of the project before GSoC
  * The addition that the project will bring to the software
  * Timeline
* Author
* Mentors
* Bonding period report
* Coding period weekly reports
* Project
  * Rule _**Must be disjoint**_
  * Rule _**Must not have dangles**_
  * Rule _**Must be larger than cluster tolerance**_
* Relevant documentation

***

### Project proposal

***
### Brief description of idea
The mathematical foundations covered by the topology are essential in Geographic Information Systems (GIS) to, among other aspects, verify the integrity of spatial information, validate representations and correct possible errors. In this sense, my project will focus on the study and analysis of different topological rules and the appropiate actions in each one of them for its execution as well as its implementation and optimization in the toolbox with some topological functionalities that gvSIG desktop already provides for ensure the quality of geometric data.

In particular, I will develop three rules that cover the three possible geometric entities (point, line and polygon). For the entity ''point'', the rule known as ''Must be disjoint'' requires that the points be separated spatially from other points of the same entity class, so the overlapping points are considered to be errors. This rule is very useful so that the points do not coincide or duplicate within the same entity class as the light poles. For the "line" entity, the rule called "Must not have dangles" requires that a line entity must touch the lines of the same feature class at both ends. An end that is not connected to another line is called "Node dangle" and therefore it is considered an error. A clear example of this are the streets, although there may be exceptions in dead ends. Another rule to develop, required in topology, and that can be used for both lines and polygons entities is the rule “Must be larger than cluster tolerance”. In this norm, it is necessary that an entity does not collapse during the validation process. If the rule is violated, the original geometry remains intact.
### State of the project before GSoC
Currently, in gvSIG desktop, it is only posible to apply some topological rules regarding an entity that does not contain a null geometry, that each polygon of a polygon layer always contains a point in another layer and that two polygon geometries do not overlap between them. In some of these rules it is still necessary to develop the appopiate actions to be able to apply them.
### The addition that the project will bring to the software
With the implementation of new topological rules for vector entities in gvSIG desktop, the capabilities and functionalities of this open source appplication will be increased to validate geometric relationships, or of another nature, of geographic data and correct error derived in the generation of them.
### Timeline
May 6, 2019 - May 27, 2019 (**_Community Bonding Period_**)
* Get to know and communicate regularly my mentors through chat and email
* Study and review of topological foundations
* Study of some topological rules implemented in gvSIG (theory and code)
* Study in depth some aspects Java language
* Familiarize with the scripting documentation in jython provided by gvSIG
* Installation gvsig application and the necessary packages
* Set up repository and wiki page for my project
* Introduce myself and my project in Mailing Lists (OsGeo-GSoC and dev gvSIG)

May 27, 2019 - August 26th, 2019 (**_Coding Period_**)
  * First evaluation period
    * Week 1 (May 27th - June 2nd)
      * Topological rule: Must be disjoint
      * Define the necessary actions or solutions
      * Implement code
      * Weekly report 1
    * Week 2 (June 3rd - June 9th)
      * Topological rule: Must be disjoint
      * Define the necessary actions or solutions
      * Implement code
      * Weekly report 2
    * Week 3 (June 10th - June 16th)
      * Rule´s test, debug and optimization
      * Document the rule, actions and code created
      * Weekly report 3
    * Week 4 (June 17th - June 23rd)
      * Rule´s test, debug and optimization
      * Document the rule, actions and code created
      * Weekly report 4
  * Second evaluation period
    * Week 5 (June 24th - June 30th)
      * Topological rule: Must not have dangles
      * Define the necessary actions or solutions
      * Implement code
      * Weekly report 5
      * **_Submit Phase 1 evaluations_**
    * Week 6 (July 1st - July 7th)
      * Topological rule: Must not have dangles
      * Define the necessary actions or solutions
      * Implement code
      * Weekly report 6
    * Week 7 (July 8th - July 14th)
      * Rule´s test, debug and optimization
      * Document the rule, actions and code created
      * Weekly report 7
    * Week 8 (July 15th - July 21st)
      * Rule´s test, debug and optimization
      * Document the rule, actions and code created
      * Weekly report 8
  * Third evaluation period
    * Week 9 (July 22nd - July 28th)
      * Topological rule: Must be larger than cluster tolerance
      * Define the necessary actions or solutions
      * Implement code
      * Weekly report 9
      * **_Submit Phase 2 evaluations_**
    * Week 10 (July 29th - August 4th)
      * Topological rule: Must be larger than cluster tolerance
      * Define the necessary actions or solutions
      * Implement code
      * Weekly report 10
    * Week 11 (August 5th - August 11th)
      * Rule´s test, debug and optimization
      * Document the rule, actions and code created
      * Gather all group work in one place
      * Weekly report 11
    * Week 12 (August 12th - August 18th)
      * Rule´s test, debug and optimization
      * Document the rule, actions and code created
      * Gather all group work in one place
      * Weekly report 12
    * Week 13 (August 19th - August 26th)
      * **_Submit Final work product_ and _Final mentor evaluation_**
### Author
Héctor Tundidor Hernández

Twitter account: @H_ector323

Link repository: https://github.com/hecnita/gvsig-gsoc2019-topology

### Mentors
1st mentor: _Óscar Martínez_

2st mentor: _Alfred de Jager_

### Bonding period report 

[Bonding period report](https://github.com/hecnita/gvsig-gsoc2019-topology/blob/master/reports/bonding_period_report.pdf)
### Coding period weekly reports
  * First evaluation period
    * Weekly [report 1](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-1) (May 27th - June 2nd)
    * Weekly [report 2](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-2) (June 3rd - June 9th)
    * Weekly [report 3](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-3) (June 10th - June 16th)
    * Weekly [report 4](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-4) (June 17th - June 23rd)
  * Second evaluation period
    * Weekly [report 5](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-5) (June 24th - June 30th)
      * **_Phase 1 evaluations_**
    * Weekly [report 6](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-6) (July 1st - July 7th)
    * Weekly [report 7](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-7) (July 8th - July 14th)
    * Weekly [report 8](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-8) (July 15th - July 21st)
  * Third evaluation period
    * Weekly [report 9](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-report-9) (July 22nd - July 28th)
      * **_Phase 2 evaluations_**
    * Weekly [report 10](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-10) (July 29th - August 4th)
    * Weekly [report 11](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-11) (August 5th - August 11th)
    * Weekly [report 12](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Report-12) (August 12th - August 18th)
    * Weekly [final report](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Weekly-Final-Report) (August 19th - August 25th)
      * **_Final work product_ and _Final mentor evaluation_**

###  Project
  * Rule [_**Must be disjoint**_](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Rule-Must-be-disjoint)
  * Rule [_**Must not have dangles**_](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Rule-Must-not-have-dangles)
  * Rule [_**Must be larger than cluster tolerance**_](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Rule-Must-be-larger-than-cluster-tolerance)

### Relevant documentation
* [Download gvSIG desktop](http://www.gvsig.com/es/productos/gvsig-desktop/descargas)
* [gvSIG Association. Scripting Developer Guide](http://downloads.gvsig.org/download/web/es/build/html/scripting_devel_guide/2.4/index.html)
* [Topological rules project](http://devel.gvsig.org/svn/gvsig-projects-pool/org.gvsig.topology/trunk/org.gvsig.topology/org.gvsig.topology.lib/org.gvsig.topology.lib.impl/src/main/java/org/gvsig/topology/rule/)
* [API gvSIG](http://downloads.gvsig.org/download/gvsig-desktop-testing/dists/2.4.0/docs/javadocs/html/)
* [gvSIG blog. "Towards gvSIG 2.5: Topology"](https://blog.gvsig.org/2019/02/12/towards-gvsig-2-5-topology/)
* [Rules development guide](https://docs.google.com/document/d/1th0CVKOr918ltBI9czTJsRKAYSGnY6xpiY1R2415QMU/edit?usp=sharing)
* [gvSIG Association. Carrera, Mario. gvSIG desktop scripting GeometriesTo2D](https://github.com/gvSIGAssociation/gvsig-desktop-scripting-GeometriesTo2D/blob/1a72ccb9ac00fb749217608bf29fdc26503cdc0c/geometriesTo2D.py)
* [gvSIG Association. Martínez, Óscar. gvSIG desktop scripting SetZFromRaster](https://github.com/gvSIGAssociation/gvsig-desktop-scripting-SetZFromRaster/blob/f7f4af4803e4c8cf0ded65f771f97a759314e12f/setZFromRaster.py)
* [gvSIG Association Repository](https://github.com/gvSIGAssociation)
* [Scripting Tutorial video 1](https://www.youtube.com/watch?v=IviqhKamaqU)
* [Scripting Tutorial video 2](https://www.youtube.com/watch?v=NmtYhPOMS44&t=1194s)
* [Scripting Tutorial video 3](https://www.youtube.com/watch?v=NYbH1UCMPsY)
      
