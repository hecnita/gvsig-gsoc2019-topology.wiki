*  _**Rule name:**_ TopologyRuleMustBeLargerThanClusterTolerance
* _**Description:**_ Requires that a feature does not collapse during a validate process and applies to all line and polygon features. In other words, the vertices of each feature of these types of geometries must be spaced a distance greater than the tolerance established by the user in the topological plan rule. Vertices that fall within the tolerance are defined as coincident and are snnaped together. This rule is mandatory for all topology.
* _**Repository:**_
* _**Abstract previous analysis**_

  This rule will be applied to a single dataset. gvSIG, already has the spatial indexes integrated in the topology framework. Specifically, it uses the Quad Tree spatial index. This means that, in general, for any shapefile file, spatial indexes will be created automatically. For other table files like H2, postgres, etc, they will not be created automatically. The rule must take this circumstance into account. Also, tolerance must be taken into account so that the rule has some margin or flexibility, as determined by the user. In order to correct the features, an action is proposed that solves these topological errors and that consists in deleting the entire feature.
* _**Approach to solving the problem**_

  The steps followed in the rule development are next:
   * _Input data_. As an input data will be used lines and polygons layers. These layers that serves to test the rule and action code during its development.
   * _Algorithm_. For each feature in the dataset, it is checked whether the distance from each of its vertices to the rest of the vertices of the same feature is larger than the tolerance established by the user. If the distance is less than the tolerance, the line or polygon is considered an error.

      To implement this rule, the check method for feature is invoked. In the case of spatial indexes, the geometry's vertices of said feature are traversed and it is verified if the distance between them is larger than the tolerance. When a distance between vertices less than the tolerance is detected, the entire geometry is marked as an error.

   * _Output data_. As an output, an error report will be obtained in the error inspector of the topology plan, where each record will report an error found in a line or polygon feature.

   * _Actions_. To correct the errors, one action will be implemented.
      * **_deleteAction_**. This action will remove polygon and line features that collapse during the validate process bassed on the topology's tolerance.

        To implement the action code, the feature marked as error is deleted.
* _**Tracing**_

  - [x] Abstract previous analysis
  - [x] Approach to solving the problem
  - [ ] Repository
  - [ ] Coding
  - [ ] Test
  - [ ] Debug
  - [ ] Optimization
  - [ ] Documentation