## Basic usage

1) Run e.g. `MartiniGlass -p topol.top`. This will produce:
   1) Edited *_vis.itp files for all the molecules in your system described in the input .top file.  
      * NB. by default, virtual sites will be rewritten as "real", with bonds between the sites and their constructing atoms. 
      To stop this, use the `-vs` flag.
   2) `vis.top`, a new .top file for your system and the visualisable topologies. `cg_bonds-v6.tcl` requires absolute paths to your itps, which is solved by running the script.
   3) Optionally by providing the .gro file you plan to visualise, you can write an index file without containing your system without water to use in processing your trajectory. 
   Something like `gmx trjconv -f traj_comp.xtc -s topol.tpr -n index.ndx -pbc mol -o vis.xtc` will write new trajectory using the index file provided. As there is only one index group,
   no further interaction with `trjconv` is required. 
      * NB. if you use this option, then `vis.top` will not contain an entry for the waters in your system at all.
2) Load your simulation into vmd:
   * To get ready access to `cg_bonds-v6.tcl` and `vis.vmd`, add the `-vf` flag to `MartiniGlass` and have these files written to the current directory.
   * `vmd frame.gro trajectory.xtc -e vis.vmd` will load your new topologies automatically, assuming `cg_bonds-v6.tcl` exists in some form in the directory you're looking at.
   Otherwise you'll have to interact with VMD directly: 
      1) load your system: `vmd frame.gro trajectory.xtc`
      2) load cg_bonds: `source cg_bonds6.tcl`
      3) load your visualisable topologies: `cg_bonds -top vis.top`
3) Visualise your simulation with bonds in Martini!


## File formats

### Input
We assume the input topology looks like something as follows:

```
#include "martini_v3.0.0.itp"
#include "martini_v3.0.0_solvents_v1.itp"
#include "martini_v3.0.0_ions_v1.itp"
#include "my_protein.itp"
#include "something_else.itp"

[ system ]
system name

[ molecules ]
Protein 10
W         1000
something_else   10
NA               10
CL               10
```

### Output

Running `MartiniGlass -p topol.top -f frame.gro` on the above system, together with a .gro file that you want an index file for
will produce the following output:

```
#include "/absolute/path/to/file/my_protein_vis.itp"
#include "/absolute/path/to/file/something_else_vis.itp"
#include "/absolute/path/to/file/NA_vis.itp"
#include "/absolute/path/to/file/CL_vis.itp"

[ system ]
system name

[ molecules ]
Protein_vis 10
something_else_vis   10
NA_vis               10
CL_vis               10
```
So the differences are:
1) The input topologies are:
   * Now written with absolute paths to the directory they were found in
   * For the molecules of interest in your system, new visualisable topologies have been written and included
2) The [ molecules ] directive of the file:
   * Lists the new names of the visualising topologies
   * No longer has an entry for the water in the system, because a water-less index file was written.
