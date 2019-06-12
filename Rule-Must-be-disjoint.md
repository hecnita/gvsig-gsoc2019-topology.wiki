*  _**Rule name:**_ TopologyRuleMustBeDisjointPoint
* _**Description:**_ It requires that the points be spatially separated from other points in the same layer, so any point that overlaps is an error. Therefore, this rule is useful to ensure that points are not coincident or duplicate.
* _**Repository:**_ https://github.com/hecnita/TopologyRuleMustBeDisjointPoint
* _**Abstract previous analysis and approach to solving the problem**_
   
  The steps followed in the rule development are next:
   * _Input data_. As an input data will be used different layers of points. A first layer that serves to test the code of the rule and actions during its development and other layers with more points entities, closer to reality..
   * _Algorithm_. DOING
   * _Output data_. As an output, an error report will be obtained in the error inspector of the topology plan, where each record will report an error found in a point entity. A point feature can have more than one error, so more than one record will appear for that entity.
   * _Actions_. To correct the errors, one action will be implemented.
      * **_deletePointAction_**. This action will eliminate the points that are not spatially separated taking into account the tolerance established in a previous step.

* _**Tracing**_

  - [ ] Abstract previous analysis
  - [ ] Approach to solving the problem
  - [x] Repository
  - [ ] Coding
  - [ ] Test
  - [ ] Debug
  - [ ] Optimization
  - [ ] Documentation