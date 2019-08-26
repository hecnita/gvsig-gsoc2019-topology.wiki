## Work product GSoC 2019

### Description
New topological rules have been developed in the topology framework provided by the gvSIG desktop application. Rules objective is to model spatial relationships that verify the integrity of the spatial information, validate the representations and correct possible errors. Specifically, the rules developed are _Must Be Disjoint_, _Must Not Have Dangles_ and _Must Be Larger Than Cluster Tolerance_. In addition to the rule itself, in each of them, different actions have been implemented that solve errors found in those geometries that do not meet with the rule.

### Project wiki
Project description can be seen [here](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Creation-of-new-topological-rules-in-gvSIG-desktop)

### Project Status
The three topological rules have been integrated into the gvSIG topology framework and work correctly for the cases exposed in the test files. Although a small part related to data sets in which spatial indexes cannot be created automatically is not finished in the rules code, they can be applied to these data sets as well. This code dichotomy related to spatial indexes has been removed in the must be larger than cluster tolerance rule code.

As for multipart geometries, the must be disjoint and must be larger than cluster tolerance rules and their corresponding actions take this aspect into account and are able to apply on this geometry type.  For the must not have dangles rule, given its complexity and its extension, the rule and the actions extensionAction and trimAction have not been adapted to be applied in multipart geometries. This aspect has been considered in the snapAction action.

On the other hand, and due to a gvSIG bug that does not allow updating the geometry of two features at the same time, the snapAction action has been deactivated from the rule code. However, the code of this action is fully developed and as soon as this bug is debugged and the action is activated in the rule code, the snapAction solution will execute correctly. For the same reason, it would be necessary to adapt the extendAction and trimAction actions code to be able to update the geometry of two features at the same time. These two actions have been left this way so they can be executed and tested by other users.

### Rules documentation
* [Must Be Disjoint](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Rule-Must-be-disjoint)
* [Must Not Have Dangles](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Rule-Must-not-have-dangles)
* [Must Be Larger Than Cluster Tolerance](https://github.com/hecnita/gvsig-gsoc2019-topology/wiki/Rule-Must-be-larger-than-cluster-tolerance)
### Rules repositories
* Must Be Disjoint
  * [Clone repository](https://github.com/hecnita/TopologyRuleMustBeDisjointPoint)
  * [Pull request to gvSIG source Repository](https://github.com/gvsig-sandbox/TopologyRuleMustBeDisjointPoint)
* Must Not Have Dangles
  * [Clone Repository](https://github.com/hecnita/TopologyRuleMustNotHaveDanglesLine)
  * [Pull request to gvSIG source Repository](https://github.com/gvsig-sandbox/TopologyRuleMustNotHaveDanglesLine)
* Must Be Larger Than Cluster Tolerance
  * [Clone Repository](https://github.com/hecnita/TopologyRuleMustBeLargerThanClusterTolerance)
  * [Pull request to gvSIG source Repository](https://github.com/gvsig-sandbox/TopologyRuleMustBeLargerThanClusterTolerance)

### Last GSoC 2019 Commits
* [Must be Disjoint Rule](https://github.com/hecnita/TopologyRuleMustBeDisjointPoint/commit/73faef953f23d20a88fcc261b4aa51075e05306f)
* [Must Not Have Dangles Rule](https://github.com/hecnita/TopologyRuleMustNotHaveDanglesLine/commit/3f26bba25b3dedd697b9d91a4ee5c783f53d64bf)
* [Must Be Larger Than Cluster Tolerance](https://github.com/hecnita/TopologyRuleMustBeLargerThanClusterTolerance/commit/ddf7deef47c1ded432b2cd8531364fd8c6c12198)

### Download packaged rules
* [Must Be Disjoint Rule Release](https://github.com/hecnita/TopologyRuleMustBeDisjointPoint/releases)
* [Must Not Have Dangles Rule Release](https://github.com/hecnita/TopologyRuleMustNotHaveDanglesLine/releases)
* [Must Be Larger Than Cluster Tolerance Rule Release](https://github.com/hecnita/TopologyRuleMustBeLargerThanClusterTolerance/releases)

### Getting started
The steps to perform the installation process and the implementation of the gvSIG topology framework can be seen in this [document](https://docs.google.com/document/d/1th0CVKOr918ltBI9czTJsRKAYSGnY6xpiY1R2415QMU/edit).