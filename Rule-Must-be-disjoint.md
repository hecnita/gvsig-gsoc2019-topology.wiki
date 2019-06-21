*  _**Rule name:**_ TopologyRuleMustBeDisjointPoint
* _**Description:**_ 

  Requires that points be spatially separated from other points in the same layer, so any point that overlaps is an error. Therefore, this rule is useful to ensure that points are not coincident or duplicate.
* _**Repository:**_ https://github.com/hecnita/TopologyRuleMustBeDisjointPoint
* _**Abstract previous analysis**_

  This rule will be applied to a single dataset. gvSIG, already has the spatial indexes integrated in the topology framework. Specifically, it uses the Quad Tree spatial index. This means that, in general, for any shapefile file, spatial indexes will be created automatically. For other table files like H2, postgres, etc, they will not be created automatically. The rule must take this circumstance into account. Also, tolerance must be taken into account so that the rule has some margin or flexibility, as determined by the user. In order to correct specific non-disjoint entities, an action will be created to eliminate points that violate the rule.
* _**Approach to solving the problem**_
   
  The steps followed in the rule and action development are next:
   * _Input data_. As an input data will be used different layers of points. A first layer that serves to test the code of the rule and actions during its development and other layers with more points entities, closer to reality.
   * _Algorithm_. The code needed to implement the rule in the topology framework is divided into two files:
      * **_mustBeDisjointPointRule.py_** Generically, this class checks whether non-disjoint point entities exist, taking into account whether the dataset to be analyzed has spatial indexes or not.

        In addition, for each point entity to be analyzed, a buffer is created with the tolerance established in the topological plan and it is verified that it is disjoint with the rest of the point entities without buffer in the same layer.

        With these conditions, the topological errors, that is, those non-disjoint entities, would be reported to the error inspector.
      * **_mustBeDisjointPointRuleFactory.py_** This class creates the rule must be disjoint and registers it in the framework of topology.
   * _Output data_. As an output, an error report will be obtained in the error inspector of the topology plan, where each record will report an error found in a point entity. A point feature can have more than one error, so more than one record will appear for that entity.
   * _Actions_. To correct the errors, one action will be implemented.
      * **_deletePointAction.py_**. This action will eliminate the points that are not spatially separated taking into account the tolerance established in a previous step. To do this, the execute method allows to delete those point entities that appear registered in the error inspector.
   * _Test_. In order to test the code different datasets have been used. Keep in mind that the datasets have different projections (EPSG), so the tolerance is established depending on the projection. If a tolerance with value 0 is provided, the code will take the point geometry, without buffer, to perform the analysis.
      * **_[testPoints](https://github.com/hecnita/TopologyRuleMustBeDisjointPoint/tree/master/test)_**. This dataset, in shape format, has been created to test the code during its development. It contains few points and the geometry dimension is Point2D. It has reported topological errors in those cases where the points are duplicated and where the points are considered non-disjoint because they are included within the tolerance buffer.
      * **_[well dataset](http://www.anh.gov.co/en-us/Banco%20de%20informacion%20petrolera/EPIS/Paginas/Seleccion-de-datos.aspx)_**. It is a dataset that contains the wells located in Colombia. It contains more than 16,000 points and the geometry dimension is Point3DM. At first no topological errors were reported despite the fact that there are points that are not disjoint for the established tolerance. This circumstance is due to a bug in the java source code. For the point geometries with dimensions Point3DM, Point3D and Point2DM, it was not considered to do when the incoming geometry was null and when evaluating said condition in the rule code an error was notified and stopped the execution. This lack was treated with my tutor and corrected for future versions of gvSIG. This dataset will be used again to verify that the code works correctly with this type of point dimensions. In this [link](https://redmine.gvsig.net/redmine/projects/gvsig-desktop/repository/revisions/44298/diff/trunk/org.gvsig.desktop/org.gvsig.desktop.compat.cdc/org.gvsig.fmap.geometry/org.gvsig.fmap.geometry.jts/src/main/java/org/gvsig/fmap/geom/jts/primitive/point/Point3DM.java?utf8=%E2%9C%93&type=sbs) you can see the Java source code bug for one of the dimensions and the debugging carried out.
      * **_[Listed Buildings](https://services.historicengland.org.uk/NMRDataDownload/default.aspx)_**. This dataset contains points that represent singular buildings and is used to test the code with many more geometries, specifically 378,646 records. The geometry dimension is Point2D. It has been able to find 12 topological errors in approximately 7 minutes.
      * **_[multipoint](https://github.com/hecnita/TopologyRuleMustBeDisjointPoint/tree/master/test)_**. This created shape file contains, as its name suggests, multipoint entities. It can be seen, if you play with tolerance, that topological errors are considered as groups of points or others. In any case, the complete cluster is considered as a topological error and the implemented action will erase it.

* _**Tracing**_

  - [x] Abstract previous analysis
  - [x] Approach to solving the problem
  - [x] Repository
  - [x] Coding
  - [x] Test
  - [x] Debug
  - [ ] Optimization
  - [ ] Documentation

* _**Note**_: Now I am working on the part of the rule code that allows you to use files that do not create spatial indexes automatically.