*  _**Rule name:**_ TopologyRuleMustNotHaveDanglesLine
* _**Description:**_ Requires that a line feature must touch line features from the same layer at both ends. An endpoint that is not connected to another line is an error, called dangle, although there are exceptions. Therefore, the anchors or intersections of the linear elements must be solved correctly, based on semantic criteria, such as line direction, and tolerance in each case, so that there are no free ends by overshoot and unsershoot.
* _**Repository:**_ https://github.com/hecnita/TopologyRuleMustNotHaveDanglesLine
* _**Abstract previous analysis**_

    This rule will be applied to a single dataset. gvSIG, already has the spatial indexes integrated in the topology framework. Specifically, it uses the Quad Tree spatial index. This means that, in general, for any shapefile file, spatial indexes will be created automatically. For other table files like H2, postgres, etc, they will not be created automatically. The rule must take this circumstance into account. Also, tolerance must be taken into account so that the rule has some margin or flexibility, as determined by the user. In order to correct dangling nodes by excess and default, different actions are proposed to solve these topological errors. These are extend, trim and snap.

* _**Approach to solving the problem**_
   
  The steps followed in the rule development are next:
   * _Input data_. As an input data will be used different layers of lines. A first layer that serves to test the code of the rule and actions during its development and other layers with more line entities, closer to reality, such as networks of streets, roads and drains.
   * _Algorithm_. For each line in the dataset, it is checked whether its ends intersect with another line in the dataset (including itself). If it does not intersect with any of them, it is considered an error.

      To implement this rule, the check method for feature is invoked. In the case of spatial indexes, an extreme is obtained from the geometry of said feature and checked if it intersects with any of the dataset filtered lines. If it does not intersect, the endpoint is added to the error report so that the dangle node can be displayed. This process is repeated with the other line endpoint of said feature.
To check if the line intersects with itself, the line is cloned, an end segment is deleted and it is checked if the cloned line intersects with the deleted segment end. The operation is repeated for the other line end.
   * _Output data_. As an output, an error report will be obtained in the error inspector of the topology plan, where each record will report an error found in a line entity. A line feature can have more than one error, so more than one record will appear for that entity.
   * _Actions_. To correct the errors, three actions will be implemented.
      * **_ExtendAction_**. This action will extend the dangling end of line features if they fix to other line features within a given distance. If the distance value is 0, lines will extend until they fix to a feature. If no feature is found, the feature will not extend and the error of feature remain on the Topology plan error inspector.

        To implement the action code, the slope of the last line segment to be extended is obtained and together with the distance given as input data, a new vertex is calculated from the dangle node by trigonometry. With this new vertex and the dangling node a segment is created and it is checked if it intersects with the rest of the dataset lines. If it intersects more than once you get the nearest intersection point that will be the necessary vertex to extend the line. In the case that the user enters a value of 0 for the distance, it is necessary to set a very large value. Therefore, the diagonal of the envelope of the dataset is calculated and it is assign as value for the distance.
      * **_TrimAction_**. This action will trim dangling line features if a point of intersection is found within a given distance, otherwise the feature will not be trimmed.

        The idea to implement the action code is to calculate what linear geometries intersect with the line to be trim within a distance given by the user, stay with the closest one, calculate the intersection point to fix the extreme vertex and trim the original geometry
      * **_SnapAction_**. This action will snap dangling line features to the nearest line feature within a given distance. If no line feature is found, the line will not be snapped. First, they will try to snap endpoints  to the vertices, and secondly to the Edge of line features.

        To implement the rule code, the closest geometry is obtained from the error vertex of the line to snap. Similarly, the process is repeated to find the closest segment of the closest geometry from the error vertex. Once this segment have been obtained, the error vertex will first snap with its extremes if the distance to them is less than the distance established by the user and if it is not possible try to snap perpendicular to the segment if its distance is less than the one defined by the user. In the latter case, the intersection point is obtained by previously calculating the straight equations.
* _**Tracing**_

  - [x] Abstract previous analysis
  - [x] Approach to solving the problem
  - [x] Repository
  - [x] Coding
  - [x] Test
  - [x] Debug
  - [x] Optimization
  - [x] Documentation