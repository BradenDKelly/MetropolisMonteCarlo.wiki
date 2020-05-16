Implementation for rigid polyatomic Metropolis Monte Carlo with bare Coulomb, Wolf, and Ewald summation for electrostatics.

Currently SPC/E water works but is hardcoded in. I would like to:

    1) generalize input using StructArrays.jl as per my MD code
    2) implement NPT and REMC ensembles
    4) generalize structure so that a struct is an object with all the information needed to run a simulation.
    5) implement weighted Monte Carlo
    6) add algorithms for flexible molecules. This will require both moves, but also after an intra, recalculating the quaternion vector.
    7) implement alchemical free energy change calculations
    8) implement molecular dynamics
    9) implement QM/MM
