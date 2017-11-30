1. Layout
  1.1. Done, creation of different folder seperating walter_data from walter_model

2. Developing unit tests
  2.1. 'Main_run_test' developed : running the WALTer with CARIBU, in the new layout. No results are tested here.
  2.2. 'CARIBU_test' to develop, identify 
  2.3. 'lsystem_cut' to develop the id mapping problem after a modul cut

3. Correct geometry
  3.1. Remove dispensable cylinders (ie. nested sheath) to avoid the computation of potentials infinitesimal triangles
  3.2. Branch Leaf shape taken from ADEL, which can allow truncature of leaves during the growth out of the sheath
  3.3. Set a MVL (minimum visible length) parameter to avoid the computation of infinitesimal shapes (leading to infinitesimal triangles)

