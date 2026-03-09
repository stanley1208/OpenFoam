# OpenFOAM Learning Guide

This note is a simpler roadmap based on the OpenFOAM User Guide:
`https://www.openfoam.com/documentation/user-guide`

The full guide is correct, but it can feel dense at first. The easiest way to learn OpenFOAM is to study it in this order:

1. Understand what a case is.
2. Learn the 3 main folders in a case.
3. Run a tutorial without changing much.
4. Change one thing at a time: mesh, boundary conditions, solver settings.
5. Visualize results in ParaView.

## 1. The Main Idea

OpenFOAM is easiest when you think of it like this:

- A **case** is one simulation project.
- A **solver** is the program that solves a kind of physics problem.
- A **utility** is a helper tool for meshing, conversion, checking, or post-processing.
- Most of your work is editing text files inside a case directory.

If you remember only one thing, remember this:

**OpenFOAM = choose a tutorial case -> understand its folders -> run it -> change one file -> run again.**

## 2. The 3 Most Important Folders

Every beginner should learn these first:

### `0`

This folder contains the initial fields and boundary conditions.

Common files:

- `U` = velocity
- `p` = pressure
- Sometimes `T`, `k`, `epsilon`, `omega`, etc.

What you usually edit here:

- `internalField`
- `boundaryField`
- patch names like `inlet`, `outlet`, `walls`

### `constant`

This folder contains mesh and physical properties.

Common contents:

- `polyMesh/` = mesh files
- `transportProperties` = viscosity and related properties
- turbulence or thermophysical property files depending on the solver

### `system`

This folder controls how the simulation runs.

The 3 most important files are:

- `controlDict` = time, write frequency, run controls
- `fvSchemes` = numerical discretization schemes
- `fvSolution` = linear solvers, tolerances, PISO/SIMPLE settings

## 3. The Best Beginner Mental Model

When you open a case, ask these 5 questions:

1. Which solver is being used?
2. What geometry or mesh is being solved?
3. What are the boundary patches called?
4. What fields are initialized in `0/`?
5. What run controls are set in `system/`?

If you can answer those 5 questions, you already understand a large part of the case.

## 4. Learn These Files First

Do not try to learn every file at once. Start with this order:

1. `system/controlDict`
2. `0/U`
3. `0/p`
4. `constant/transportProperties`
5. `system/fvSchemes`
6. `system/fvSolution`
7. `constant/polyMesh/blockMeshDict` if the mesh is generated with `blockMesh`

## 5. What The User Guide Is Really Telling You

Here is the beginner version of the main chapters.

### Chapter 2: OpenFOAM cases

This is the foundation chapter.

What to learn:

- OpenFOAM cases are folder-based.
- Files are dictionary-style text files.
- Syntax is flexible, readable, and usually ends entries with `;`
- Dimensions matter. OpenFOAM checks units.

What to focus on:

- dictionaries
- lists
- vectors like `(1 0 0)`
- dimensions like `[0 1 -1 0 0 0 0]`
- `internalField` and `boundaryField`

### Chapter 3: Running applications

This chapter explains that OpenFOAM has:

- **solvers** for physics
- **utilities** for setup and processing

For a beginner, the key lesson is:

Run tutorials first before building anything from scratch.

### Chapter 4: Mesh generation

Start with `blockMesh`, not `snappyHexMesh`.

Why:

- `blockMesh` is simpler.
- It teaches how OpenFOAM thinks about geometry.
- It helps you understand patches, vertices, blocks, and cell counts.

Only move to `snappyHexMesh` after you are comfortable with simple tutorial cases.

### Chapter 5: Models and physical properties

This chapter matters because bad physics setup causes bad results even when the case runs.

Start by learning:

- boundary conditions
- transport properties
- laminar vs turbulence choices

Do not try to memorize all boundary conditions. Just learn the common ones:

- `fixedValue`
- `zeroGradient`
- `noSlip`
- `empty`
- `symmetryPlane`
- `inletOutlet`

### Chapter 6: Solving

This is where many beginners get overwhelmed.

Use this simpler view:

- `controlDict` = when to start, stop, and write
- `fvSchemes` = how equations are discretized
- `fvSolution` = how equations are numerically solved

If a case is unstable, these are often the first places to inspect.

### Chapter 7: Post-processing

This is where the results become understandable.

Learn `paraFoam` and ParaView early.

At minimum, know how to:

- open a case
- select fields
- move through time steps
- create slices
- plot contours
- view vectors

## 6. The First Things You Should Practice

Practice these in order.

### Practice 1: Read a case without running it

Pick a simple tutorial and inspect:

- `0/`
- `constant/`
- `system/`

Your goal is just to explain what each file does.

### Practice 2: Run a tutorial unchanged

Do not edit anything yet.

Your goal:

- confirm the case runs
- see what new time folders appear
- open the result in ParaView

### Practice 3: Change one boundary condition

Examples:

- change inlet velocity
- change pressure value
- change wall type if the tutorial allows it

Then run again and compare results.

### Practice 4: Change the mesh resolution

If the case uses `blockMesh`, change the cell counts in `blockMeshDict`.

Your goal:

- see how accuracy and runtime change
- connect mesh quality to solution behavior

### Practice 5: Change write settings

Edit `system/controlDict`:

- `endTime`
- `deltaT`
- `writeInterval`

This helps you understand time stepping and output behavior.

### Practice 6: Read `fvSchemes` and `fvSolution` without fear

At first, do not optimize them. Just identify:

- which time scheme is used
- which divergence scheme is used
- which solver is used for `p`
- which solver is used for `U`
- whether the algorithm is `PISO` or `SIMPLE`

## 7. A Good Beginner Study Order

Use this order instead of trying to read the whole guide front to back.

1. Chapter 2.1: case structure
2. Chapter 2.2: dictionary syntax
3. Chapter 4.3: `blockMesh`
4. Chapter 5.1: boundary conditions
5. Chapter 6.1: `controlDict`
6. Chapter 6.2: `fvSchemes`
7. Chapter 6.3: `fvSolution`
8. Chapter 7.1: `paraFoam`

This order is much easier than reading the guide in strict chapter order.

## 8. What To Ignore For Now

You do not need to master these on day one:

- parallel runs
- advanced turbulence models
- `snappyHexMesh`
- custom C++ coding
- `#codeStream`
- complex multi-region or compressible setups

Those are useful later, but they slow down beginners at the start.

## 9. A 7-Day Beginner Plan

### Day 1

Learn the case structure:

- `0`
- `constant`
- `system`

### Day 2

Read two tutorial cases and identify:

- solver
- mesh
- fields
- boundary patches

### Day 3

Run one simple tutorial and open it in ParaView.

### Day 4

Edit one boundary condition and rerun.

### Day 5

Edit `blockMeshDict` cell counts and rerun.

### Day 6

Read `controlDict`, `fvSchemes`, and `fvSolution` line by line.

### Day 7

Explain one tutorial case in your own words:

- physics
- solver
- mesh
- boundary conditions
- main result

If you can explain one tutorial clearly, your understanding is already growing fast.

## 10. The 10 Most Important OpenFOAM Words

- **case**: one simulation folder
- **solver**: program for a physics problem
- **utility**: helper tool
- **patch**: named boundary region
- **field**: variable such as `U` or `p`
- **dictionary**: OpenFOAM text configuration file structure
- **mesh**: computational cells and boundaries
- **boundary condition**: rule at a patch
- **scheme**: discretization method
- **tolerance**: convergence target for iterative solution

## 11. Beginner Mistakes To Avoid

- Changing many files at once
- Starting with a complex geometry
- Jumping into turbulence too early
- Ignoring units and dimensions
- Forgetting to check patch names
- Editing `fvSchemes` and `fvSolution` before understanding the baseline case
- Trying to memorize everything instead of learning by rerunning tutorials

## 12. A Simple Workflow For Every New Case

Use this checklist:

1. Read `controlDict` to find the application and run settings.
2. Read `0/U` and `0/p`.
3. Read `constant/transportProperties`.
4. Inspect the mesh source: `blockMeshDict` or imported mesh files.
5. Run the case.
6. Check the log for errors or residual behavior.
7. Open in ParaView.
8. Change one thing only.
9. Rerun and compare.

## 13. If You Feel Lost, Start Here

Whenever a case feels confusing, return to these four questions:

1. What solver is this?
2. What are the patches?
3. What are the initial and boundary conditions?
4. What are the run controls?

That usually reveals most of what the case is doing.

## 14. How I Can Help You Next

I can help you continue in a much more practical way from here. For example, I can:

- explain any tutorial case line by line
- explain `0/U`, `0/p`, `controlDict`, `fvSchemes`, or `fvSolution`
- make you a beginner cheat sheet
- build a step-by-step learning path for the exact OpenFOAM version you use
- help you run your first case on this machine

## 15. Recommended Next Step

Pick one simple tutorial case and study only these files first:

- `system/controlDict`
- `0/U`
- `0/p`
- `constant/polyMesh/blockMeshDict` or the mesh source

That is the fastest path from "I see many files" to "I understand this case".
