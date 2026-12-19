<p align="left">
  <img src="docs/src/assets/logo.svg" alt="HybridSystems.jl logo" width="300">
</p>

# HybridSystems.jl

[![docs-stable](https://img.shields.io/badge/docs-stable-blue.svg)](https://blegat.github.io/HybridSystems.jl/stable/index.html)
[![docs-latest](https://img.shields.io/badge/docs-latest-blue.svg)](https://blegat.github.io/HybridSystems.jl/latest/index.html)
[![Build Status](https://github.com/blegat/HybridSystems.jl/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/blegat/HybridSystems.jl/actions/workflows/ci.yml)
[![Codecov branch](https://codecov.io/github/blegat/HybridSystems.jl/coverage.svg?branch=master)](https://codecov.io/github/blegat/HybridSystems.jl?branch=master)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1246104.svg)](https://doi.org/10.5281/zenodo.1246104)

This package defines an interface for [hybrid systems](https://en.wikipedia.org/wiki/Hybrid_system) (abstract types and generic functions) and provides an implementation of it (concrete types).

The modeling framework it offers for hybrid systems is that of a [hybrid automaton](https://en.wikipedia.org/wiki/Hybrid_automaton). Other frameworks for modeling hybrid systems, such as hybrid (state) equations (also called flow–jump equations), are not yet covered. 

A hybrid automaton is represented by

* an automaton, that is, a graph whose vertices are the modes (also called discrete states) and whose edges are the transitions between them,
* the flow (continuous dynamics) and the invariant (also called domain) of each mode, given together as a single constrained system, whose state constraint set is the invariant,
* the guard and the reset of each transition, given together as a single constrained map, whose constraint set is the guard (a transition without a reset is given by `ConstrainedIdentityMap`),
* the switching of each transition (autonomous or controlled).

The systems and the maps are from [MathematicalSystems.jl](https://github.com/JuliaReach/MathematicalSystems.jl); the invariants and the guards can be any sets, for example from [LazySets.jl](https://github.com/JuliaReach/LazySets.jl) or [Polyhedra.jl](https://github.com/JuliaPolyhedra/Polyhedra.jl).

The goal of this package is twofold:

* help making algorithms on hybrid systems independent of the particular data structure used to represent them,
* help users to try many different tools for hybrid systems without needing to deal with different interfaces.

## Example

A thermostat keeping the temperature between 16 and 20 °C:

```julia
using HybridSystems, MathematicalSystems, LazySets

automaton = GraphAutomaton(2)                           # Modes: 1 = on, 2 = off
add_transition!(automaton, 1, 2, 1)                     # on -> off, symbol 1
add_transition!(automaton, 2, 1, 2)                     # off -> on, symbol 2

# Flows and invariants
mode_on = @system(x' = -0.1*x + 5.0, x ∈ HalfSpace([1.0], 20.0), dim=1)    # invariant x ≤ 20
mode_off = @system(x' = -0.1*x, x ∈ HalfSpace([-1.0], -16.0), dim=1)       # invariant x ≥ 16

# Guards (and identity resets)
on2off = ConstrainedIdentityMap(1, HalfSpace([-1.0], -20.0))               # guard x ≥ 20
off2on = ConstrainedIdentityMap(1, HalfSpace([1.0], 16.0))                 # guard x ≤ 16

# The reset maps and the switchings are indexed by the symbols of the transitions
H = HybridSystem(automaton, [mode_on, mode_off], [on2off, off2on], [AutonomousSwitching()])
```

## Related packages

The following packages build on this interface:

* [SpaceExParser.jl](https://github.com/JuliaReach/SpaceExParser.jl): parsing models in the [SpaceEx](http://spaceex.imag.fr/) modeling language into hybrid systems (a representation only, no algorithms).
* [SwitchOnSafety.jl](https://github.com/blegat/SwitchOnSafety.jl): computing invariant sets of hybrid systems.
* [ReachabilityAnalysis.jl](https://github.com/JuliaReach/ReachabilityAnalysis.jl): computing reachable states of hybrid dynamical systems.
* [Dionysos.jl](https://github.com/dionysos-dev/Dionysos.jl): solving optimal control problems on hybrid systems.
* [HybridSystemsSimulation.jl](https://github.com/hurak/HybridSystemsSimulation.jl): simulating individual executions (runs) of hybrid automata.