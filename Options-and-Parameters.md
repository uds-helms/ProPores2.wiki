## Run Commands
At least one of these is required for execution on the command line.

**Pore ID [pore-id]:** Identifies all pores in a given protein PDB file, and for each pore generates a tab-separated file with lining residues and a pseudo PDB file with the empty space within the pore. The pseudo PDB file can be used for visualising the pore together with the protein.

**Axis Trace [axis-trace]:** Determines the axis of a pore or cavity and writes it into a pseudo PDB file for visualisation. Some pores have multiple axes, in which cases several output files are generated.

**Gate Opening [gate-open]:** Rotates the shared lining residues of two neighbouring pores in an effort to open the gate between them as much as possible. The result is a PDB file of the entire protein with the rotated residues.

## Required
**PDB input file [-i \<path>]:**  Required file with protein information such as IDs, names and coordinates of atoms and residues in Protein Data Bank (.pdb) format.

**Result directory [-o \<path>]:**   Directory that is going to contain a sub-directory of the current PROPORES run. Output files can include files for identified pores (pseudo-PDB), their axes (pseudo-PDB) and lining residues (tab-separated), as well as versions of the input protein (PDB) withopen gates between neighbouring pores. If the sub-directory already exists and pore-ID is run, its content will get deleted!

PDB and pseudo-PDB files can be visualised with PDB-viewers such as Chimera or PyMOL.

## General options
  -h, --help                  Show this help message.

**Result name [--name \<string>]:** Name of the result sub-directory as well as prefix of all output files. If the field is left blank, the name of the input protein PDB file is automatically used. Example: If the input PDB file is "example_data/1EA5.pdb", then this defaults to "1EA5". If the result directory is "results/", all results will be written to "results/1EA5/".

**Hydrogen processing [--h-atom \<number>]:** This setting allows to fine-tune how hydrogen atoms should be dealt with when reading in the input protein file, and can distinguish between hydrogen atoms in PDB protein atom records (ATOM) and hydrogen atoms in non-protein atom records (HETATM). The options are:
* 0: keep all H atoms
* 1: remove all H atoms
* 2: remove only H atoms in ATOM records
* 3: remove only H atoms in HETATM records
The default behaviour is to keep all hydrogen atoms.

  --hetero <number>           Filter HETATM records in the PDB:

                              0: keep all hetero atoms

                              1: remove all hetero atoms

                              2: remove all hetero atoms except dummy atoms

                              3: remove only dummy hetero atoms

                              [default: keep all hetero atoms]

  --keep-alternative          Load alternative locations of atoms in addition to the primary
                              location. [default: false]

  --skip-non-std-amino-acids  Do not load atoms of non-standard residues (= not one of the 20
                              'classical' amino acids) from ATOM records. HETATM records are
                              unaffected by this setting. [default: false]
## Pore-ID options
**Resolution [-b  \<decimal>]:** Pore ID places the protein on a 3D grid. The resolution specifies the length of a single grid box. The smaller the resolution value, the more fine-grained the computed pores, but also the potentially longer the required runtime. The unit is Ångström and the default value is 1.0 Å.

**Solvent radius [-s \<decimal>]:**  To identify pores on the surface, Pore ID checks if enclosed areas in the protein are accessible for the surrounding solvent, i.e. water molecules with a radius of 1.4 Å. If the value is increased, hollow areas in the protein must also be accessible for these larger molecules to be classified as pores and not cavities. The unit is Ångström and the default value is 1.2 Å.

  -p <decimal>                Probe radius in Angstrom. The higher the value, the deeper pore
                              regions have to be on the protein surface. [default: 1.4]

  -v <decimal>                Volume threshold for pores/cavities in cubic Angstrom. [default: 50]

  --mode <number>             Computation mode for pore identification:

                              0: autodetect

                              1: ray trace, which is faster for smaller proteins or larger grid box
                              lengths, but comes with increased RAM usage.

                              2: standalone, which has a low RAM usage but can be potentially a lot
                              slower

                              [default: autodetect]

  --pore-filter <number>      Generate output and analysis for

                              0: pores and cavities

                              1: only pores

                              2: only cavities

                              [default: all]

  --preparation <number>      Output files that can later be used for

                              0: axis-trace and gate-open

                              1: only axis-trace

                              2: only gate-open

                              3: no preparation

                              [default: axis-trace and gate-open]

## Axis-trace options
  -spt <number>               Minimum area of a pore surface patch in Angstrom for it to count as a
                              potential pore axis origin. [default: 30]

  -ts <path>                  Path to a file with information for determining the axis of a single
                              pore/cavity. Only needed if axis trace is not run together with pore
                              ID. [default: none]

  -td <path>                  Path to a directory with file(s) with information for determining the
                              axis of a single pore/cavity each. Only needed if axis trace is not
                              run together with pore ID. [default: none]

## Gate-open options
  -ct <decimal>               Van der Waals radius overlap tolerance (clash tolerance) for rotamer
                              generation in Angstrom. Lowering the clash tolerance can substantially
                              speed up the gate-open runtime, but too low values can also eliminate
                              all potential rotamers. [default: 0.75]

  -gs <path>                  Path to a file with information for opening the gate between a single
                              pair of two pores/cavities. Only needed if gate-open is not run
                              together with pore ID. [default: none]

  -gd <path>                  Path to a directory with file(s) with information for opening the gate
                              between a single pair of two pores/cavities. Only needed if gate-open
                              is not run together with pore ID. [default: none]

  --rotamers <path>           Custom path to the rotamer library. [default: none]

  --difficulty <number>       Filter gates by their (potential) difficulty

                              0: try to open all gates

                              1: skip very time intensive gates

                              2: skip potentially time intensive gates

                              [default: try top open all gates]

  --re-estimate               Re-estimate the difficulty after rotamers have been checked for
                              collisions before applying the difficulty threshold. [default: false]