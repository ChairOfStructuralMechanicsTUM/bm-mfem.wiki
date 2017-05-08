Nachfolgend wird beschrieben, wie das Modell einer Brücke in `bm_fem` geladen werden kann und erste Berechnungen durchgeführt werden können. Das Inputfile ist [hier](https://github.com/ChairOfStructuralMechanicsTUM/bm-mfem/wiki/Modellimport#beispiel-eines-input-files) zu finden. Das Modell stammt aus [Felippa: Introduction to the Finite Element Methods, Kap. 21](http://www.colorado.edu/engineering/CAS/courses.d/IFEM.d/IFEM.Ch21.d/IFEM.Ch21.pdf).

Zuerst wird das Modell geladen.

```matlab
io = ModelIO('validation_bridge_input.msh');
model = io.readModel;
```
Die Auflagerbedingungen werden anhand der Teilmodelle definiert.
```matlab       
model.getModelPart('fixed_support').fixDof('DISPLACEMENT_X');
model.getModelPart('fixed_support').fixDof('DISPLACEMENT_Y');
model.getModelPart('roller_support').fixDof('DISPLACEMENT_Y');
model.getAllNodes.fixDof('DISPLACEMENT_Z');
```
Nun werden die Lasten definiert.
```matlab  
addPointLoad(model.getNodes([3 5 9 11]),10,[0 -1]);
addPointLoad(model.getNode(7),16,[0 -1]);
```
Jetzt wird das System gelöst.
```matlab  
SimpleSolvingStrategy.solve(model);
```
Die Ergebnisse können nun angezeigt werden
```matlab  
actualDisplacementX = model.getAllNodes.getDofValue('DISPLACEMENT_X');
actualDisplacementY = model.getAllNodes.getDofValue('DISPLACEMENT_Y');
```