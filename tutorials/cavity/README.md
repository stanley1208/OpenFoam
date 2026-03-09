# Cavity Tutorial -- Annotated for Beginners

## What This Case Simulates

A square cavity (box) filled with fluid. The top wall (lid) slides
sideways at constant speed. The other three walls are stationary.
This creates a recirculating vortex inside the cavity.

This is the classic first CFD test case because it is simple, well-understood,
and converges quickly.

```
  lid moves -->  (1 m/s)
  +-----------+
  |           |
  |  vortex   |    Cavity: 0.1 m x 0.1 m
  |     o     |    Re = 10 (laminar)
  |           |
  +-----------+
    no-slip walls
```

## Physics

- Incompressible (constant density)
- Laminar (no turbulence)
- Newtonian fluid (viscosity does not change with shear)
- Transient (time-dependent, from rest to steady recirculation)

## Solver

**icoFoam** -- the simplest OpenFOAM solver.
Solves the Navier-Stokes equations for incompressible, laminar flow
using the PISO algorithm.

## File Map

```
cavity/
  0/                          <-- Initial conditions (t = 0)
    p                         <-- Pressure field
    U                         <-- Velocity field

  constant/                   <-- Things that do not change during the run
    transportProperties       <-- Kinematic viscosity (nu)
    polyMesh/
      blockMeshDict           <-- Mesh definition (geometry + cell counts)

  system/                     <-- Simulation controls
    controlDict               <-- Start/stop time, time step, output settings
    fvSchemes                 <-- Discretization schemes (HOW to approximate)
    fvSolution                <-- Linear solvers and algorithm (HOW to solve)
```

## How to Run (once OpenFOAM is installed)

```bash
# 1. Go to the case directory
cd tutorials/cavity

# 2. Generate the mesh from blockMeshDict
blockMesh

# 3. Run the solver
icoFoam

# 4. View results in ParaView
paraFoam
```

## What to Expect

- `blockMesh` creates the mesh files in `constant/polyMesh/`
- `icoFoam` runs 100 time steps (0 to 0.5 s, deltaT = 0.005)
- New directories appear: `0.1/`, `0.2/`, `0.3/`, `0.4/`, `0.5/`
  each containing computed `p` and `U` fields
- In ParaView you will see a single vortex forming in the cavity

## Key Numbers

| Parameter         | Value       | Where set                     |
|-------------------|-------------|-------------------------------|
| Cavity size       | 0.1 x 0.1 m| blockMeshDict (scale + verts) |
| Lid velocity      | 1 m/s       | 0/U (movingWall)              |
| Kinematic viscosity| 0.01 m^2/s | transportProperties           |
| Reynolds number   | 10          | Re = U*L/nu = 1*0.1/0.01     |
| Time step         | 0.005 s     | controlDict (deltaT)          |
| End time          | 0.5 s       | controlDict (endTime)         |
| Mesh              | 20 x 20     | blockMeshDict (400 cells)     |

## Things to Try After Your First Run

1. **Change lid speed**: edit `0/U`, change `(1 0 0)` to `(2 0 0)`.
   This doubles the Reynolds number to 20.

2. **Refine the mesh**: edit `blockMeshDict`, change `(20 20 1)` to `(40 40 1)`.
   This gives 1600 cells and sharper results.

3. **Change viscosity**: edit `transportProperties`, change `0.01` to `0.001`.
   This raises Re to 100 (stronger vortex, may need smaller deltaT).

4. **Run longer**: edit `controlDict`, change `endTime` to `1.0`.

5. **Write more often**: change `writeInterval` from `20` to `5`.
   You get output every 5 time steps instead of 20.

## Installing OpenFOAM on Windows

OpenFOAM is Linux-native. On Windows 10/11, the recommended approaches are:

### Option A: WSL (Windows Subsystem for Linux)

```powershell
# 1. Enable WSL (run PowerShell as Administrator)
wsl --install

# 2. After reboot, open Ubuntu from Start menu

# 3. Add the OpenFOAM repository and install
curl https://dl.openfoam.com/add-debian-repo.sh | sudo bash
sudo apt-get update
sudo apt-get install openfoam2312-default

# 4. Source OpenFOAM in every session
echo "source /usr/lib/openfoam/openfoam2312/etc/bashrc" >> ~/.bashrc
source ~/.bashrc

# 5. Verify
blockMesh -help
```

### Option B: Docker

```powershell
# 1. Install Docker Desktop from https://www.docker.com/products/docker-desktop

# 2. Pull the OpenFOAM image
docker pull opencfd/openfoam-default:2312

# 3. Run a container with your case mounted
docker run -it -v C:\OpenFOAM\tutorials:/home/openfoam/tutorials opencfd/openfoam-default:2312

# 4. Inside the container
cd tutorials/cavity
blockMesh
icoFoam
```

After either option, come back here and run the case.
