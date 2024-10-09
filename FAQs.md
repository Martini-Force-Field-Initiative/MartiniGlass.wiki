


### The bonds are going everywhere

This probably means that the molecules in your system are not pbc complete. 
If you do some trajectory processing as described above then hopefully it'll look better

### I did trajectory processing but my molecule doesn't look whole?

In this case, I would guess you have some kind of multimer in your system. Add fake bonds
to the topology for processing, then it can be recognised as such by gromacs.

### my system loads but I get an error!

if you get the following error:
```
atomsel : setbonds: Need one bondlist for each selected atom
```

you likely have a discrepancy between your vis.top being read by cg_bonds-v6.tcl and 
the .gro file of your system that you're actually trying to view in VMD. Ensure that 
what's in one is in the other, then this should go away.