*  _**Rule name:**_ TopologyRuleMustNotHaveDanglesLine
* _**Description:**_ Requires that a line feature must touch line features from the same layer at both ends. An endpoint that is not connected to another line is an error, called dangle, although there are exceptions. Therefore, the anchors or intersections of the linear elements must be solved correctly, based on semantic criteria, such as line direction, and tolerance in each case, so that there are no free ends by overshoot and unsershoot.
* _**Repository:**_ https://github.com/hecnita/TopologyRuleMustNotHaveDanglesLine
* _**Abstract previous analysis**_

    This rule will be applied to a single dataset. gvSIG, already has the spatial indexes integrated in the topology framework. Specifically, it uses the Quad Tree spatial index. This means that, in general, for any shapefile file, spatial indexes will be created automatically. For other table files like H2, postgres, etc, they will not be created automatically. The rule must take this circumstance into account. Also, tolerance must be taken into account so that the rule has some margin or flexibility, as determined by the user. In order to correct dangling nodes by excess and default, different actions are proposed to solve these topological errors. These are extend, trim and snap.

* _**Approach to solving the problem**_
   
  The steps followed in the rule development are next:
   * _Input data_. As an input data will be used different layers of lines. A first layer that serves to test the code of the rule and actions during its development and other layers with more line entities, closer to reality, such as networks of streets, roads and drains.
   * _Algoritmo_. DOING
   * _Output data_. As an output, an error report will be obtained in the error inspector of the topology plan, where each record will report an error found in a line entity. A line feature can have more than one error, so more than one record will appear for that entity.
   * _Actions_. To correct the errors, three actions will be implemented.
      * **_ExtendAction_**. This action will extend the dangling end of line features if they fix to other line features within a given distance. If no feature is found, the feature will not extend and the error of feature remain on the Topology plan error inspector.
      * **_TrimAction_**. This action will trim dangling line features if a point of intersection is found within a given distance, otherwise the feature will not be trimmed.
      * **_SnapAction_**. This action will snap dangling line features to the nearest line feature within a given distance. If no line feature is found, the line will not be snapped. First, they will try to snap endpoints  to the vertices, and secondly to the Edge of line features.
* _**Tracing**_

  - [ ] Abstract previous analysis
  - [ ] Approach to solving the problem
  - [x] Repository
  - [ ] Coding
  - [ ] Test
  - [ ] Debug
  - [ ] Optimization
  - [ ] Documentation