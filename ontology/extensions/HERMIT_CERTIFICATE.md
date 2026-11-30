# HermiT consistency certificate — hardware socket module

- **isConsistent**: `True`
- **unsatisfiable classes**: 0
- **reasoner**: HermiT (owlready2)
- **module**: `ontology/extensions/hardware-socket.owl`
- **authored**: `ontology/extensions/hardware-socket.omn`
- **EPYC 9005 cores entailed**: 8, 16, 24, 32, 36, 48, 64, 72, 96, 128, 144, 160, 192
- **cores common to both SP5 classes**: 16, 24, 32, 48, 64
- **module GB common to both SP5 classes**: 16, 32, 64, 128
- **Xeon 6 can host the base services**: `True`
- **EPYC 9005 can host the base services**: `True`

The entailments are support, not an installed core count or an installed DIMM.
A worker is placeable for the Cloudera base only when its processor class
entails at least one configuration of 16 cores and a 128 GB module, which is
Impala's published recommendation. HBase, Atlas, and Ranger sit under that floor.
Re-verify by loading the `.owl` in HermiT.
