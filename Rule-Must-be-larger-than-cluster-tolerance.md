*  _**Rule name:**_ TopologyRuleMustBeLargerThanClusterTolerance
* _**Description:**_ Requires that a feature does not collapse during a validate process and applies to all line and polygon features. In other words, the vertices of each feature of these types of geometries must be spaced a distance larger than the tolerance established by the user in the topological plan rule. Vertices that fall within the tolerance are considered errors, and therefore, defined as coincident. This rule is mandatory for all topology.
* _**Repository:**_ https://github.com/hecnita/TopologyRuleMustBeLargerThanClusterTolerance
* _**Abstract previous analysis**_ 

  This rule will be applied to a single dataset. Tolerance must be taken into account so that the rule has some margin or flexibility, as determined by the user. In order to correct the features, two actions are proposed that solves these topological errors and consists in deleting the entire feature and modifying the entities whose points are marked as error. The rule is also able to detect these errors for multipart geometries.
* _**Approach to solving the problem**_

  The steps followed in the rule development are next:
   * _Input data_. As an input data will be used lines and polygons layers. These layers that serves to test the rule and action code during its development.
   * _Algorithm_. For each feature in the dataset, it is checked whether the distance from each of its vertices to the rest of the vertices of the same feature is larger than the tolerance established by the user. If the distance is less than the tolerance, the line or polygon is considered an error.

      To implement this rule, the check method for feature is invoked. In the case of spatial indexes, the geometry's vertices of said feature are traversed and it is verified if the distance between them is larger than the tolerance. When a distance between vertices less than the tolerance is detected, the entire geometry is marked as an error.

   * _Output data_. As an output, an error report will be obtained in the error plan topology inspector, where each record will report the vertices that violate the rule, and that are considered errors, found in a line or polygon feature.

   * _Actions_. To correct the errors, one action will be implemented.
      * **_deleteFeatureAction_**. This action will remove polygon and line features that collapse during the validate process bassed on the topology's tolerance. This action can be applied to one or more Must Be Larger Than Cluster Tolerance errors.

        To implement the action code, the feature marked as error is deleted.

      * **_deletePointsAction_**. This action modifies polygon and line features whose points collapse during the validation process bassed on the topology's tolerance. This action can be applied to one or more Must Be Larger Than Cluster Tolerance errors.

        To implement the action code, it goes through the features vertices with error and the vertices that do not violate the rule are added to an the same type empty geometry as the feature in question. When a vertex is found that violates the rule, it is not added to the empty geometry and will not add any more until it finds another vertex whose distance from the last valid vertex is above the tolerance set by the user.

* _**Tracing**_

  - [x] Abstract previous analysis
  - [x] Approach to solving the problem
  - [x] Repository
  - [x] Coding
  - [x] Test
  - [x] Debug
  - [x] Optimization
  - [x] Documentation