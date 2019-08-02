*  _**Rule name:**_ TopologyRuleMustBeLargerThanClusterTolerance
* _**Description:**_ Requires that a feature does not collapse during a validate process and applies to all line and polygon features. In other words, the vertices of each feature of these types of geometries must be spaced a distance greater than the tolerance established by the user in the topological plan rule. Vertices that fall within the tolerance are defined as coincident and are snnaped together. This rule is mandatory for all topology.
* _**Repository:**_
* _**Abstract previous analysis**_
* _**Approach to solving the problem**_

  The steps followed in the rule development are next:
   * _Input data_. As an input data will be used lines and polygons layers. These layers that serves to test the rule and action code during its development.
   * _Algorithm_. For each feature in the dataset, it is checked whether the distance from each of its vertices to the rest of the vertices of the same feature is larger than the tolerance established by the user. If the distance is less than the tolerance, the line or polygon is considered an error.

      To implement this rule, the check method for feature is invoked. In the case of spatial indexes, an extreme is obtained from the geometry of said feature and checked if it intersects with any of the dataset filtered lines. If it does not intersect, the endpoint is added to the error report so that the dangle node can be displayed. This process is repeated with the other line endpoint of said feature.
To check if the line intersects with itself, the line is cloned, an end segment is deleted and it is checked if the cloned line intersects with the deleted segment end. The operation is repeated for the other line end.
   * _Output data_. As an output, an error report will be obtained in the error inspector of the topology plan, where each record will report an error found in a line entity. A line feature can have more than one error, so more than one record will appear for that entity.
   * _Actions_. To correct the errors, one action will be implemented.
      * **_deleteAction_**. This action will extend the dangling end of line features if they fix to other line features within a given distance. If the distance value is 0, lines will extend until they fix to a feature. If no feature is found, the feature will not extend and the error of feature remain on the Topology plan error inspector.

        To implement the action code, the slope of the last line segment to be extended is obtained and together with the distance given as input data, a new vertex is calculated from the dangle node by trigonometry. With this new vertex and the dangling node a segment is created and it is checked if it intersects with the rest of the dataset lines. If it intersects more than once you get the nearest intersection point that will be the necessary vertex to extend the line. In the case that the user enters a value of 0 for the distance, it is necessary to set a very large value. Therefore, the diagonal of the envelope of the dataset is calculated and it is assign as value for the distance.
* _**Tracing**_

  - [ ] Abstract previous analysis
  - [ ] Coding
  - [ ] Documentation