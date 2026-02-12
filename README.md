# Airfoil Aerodynamics Modeling – Cubic Splines and Pressure Map

This project implements cubic spline interpolation and numerical integration methods in Python to study the aerodynamics of a 2D airfoil. It reconstructs a smooth airfoil profile from discrete coordinates, computes curve lengths, and models a laminar airflow to generate a static pressure map around the wing.

## Features

- **Cubic spline interpolation (`airfoil.py`)**  
  - Custom cubic spline solver returning segment coefficients \((a,b,c,d)\) for each interval.   
  - Spline evaluation function `evaluate_spline` to sample the airfoil on a dense grid.   
  - Loader for preprocessed coordinates from `file.txt` (extrados/intrados) via a small shell script `script.sh`. 

- **Airfoil data loading (`load_foil.py`, `database.txt`)**  
  - `load_foil.py` reads raw `.dat` airfoil files (UIUC-style) and splits them into extrados/intrados point arrays.   
  - `database.txt` lists the available airfoil files used in the project. 

- **Numerical integration (`integration.py`)**  
  - Rectangle (left/right), midpoint, trapezoidal, and Simpson’s methods implemented generically.  
  - Adaptive driver that refines the number of subintervals \(N\) until a target precision \(\varepsilon\) is reached, with convergence plots for test functions such as \(\cos(x)\), \(\tan(x)\), and a degree‑4 polynomial. 

- **Pressure field computation (`pressure.py`)**  
  - Builds cubic splines for extrados and intrados and defines a family of streamlines between the airfoil and a horizontal line above/below.   
  - Computes streamline length using numerical integration, then derives local flow velocity from length (constant travel time hypothesis).   
  - Uses Bernoulli’s relation \(P = P_s + \tfrac{1}{2}\rho V^2\) to compute static pressure and produce a 2D pressure map around the airfoil.   
  - Visualization helper `plot_pressure_map` to display the pressure field with `matplotlib`, overlaying the airfoil contour. 

## Project structure

- `airfoil.py` – Cubic spline construction, spline evaluation, reading processed coordinate blocks, and plotting of refined airfoil geometry.   

- `integration.py` – Numerical integration routines (rectangles, midpoint, trapezoid, Simpson) and convergence experiments in the `__main__` block.   

- `pressure.py` – Streamline geometry, pressure computation, and pressure map plotting; contains a `__main__` example that computes and displays a pressure map. 

- `load_foil.py` – Loader for raw airfoil `.dat` files (extrados/intrados extraction).  

- `script.sh` – Helper script to reformat `file.txt` into NumPy‑friendly blocks used by `airfoil.py`. 

- `file.txt` – Preprocessed airfoil coordinate data (used by `airfoil.py`). 

- `database.txt` – List or metadata of available airfoil profiles. 

## Installation

This project uses Python and NumPy/Matplotlib.

## Usage
1. Visualize cubic spline airfoil reconstruction
``` bash
python airfoil.py 
```
This script loads airfoil coordinates from file.txt via script.sh, builds cubic splines for extrados and intrados, and plots the refined profile together with the original points. It also prints an interpolation error estimate.

2. Run numerical integration experiments
```bash
python integration.py 
```
This runs convergence experiments for different integration methods (left/right rectangles, midpoint, trapezoid, Simpson) on several test functions and shows the resulting plots.

3. Compute and plot the pressure map
```bash
python pressure.py
```

You can adjust parameters like domain heights (h_max, h_min), grid resolution (nx, ny), or static pressure P_static in the __main__ section of pressure.py.

## Results

We assume a laminar flow where the air moves along non‑intersecting streamlines.  

We restrict the wing’s zone of influence to an interval in which the streamlines follow curves whose shape varies progressively between that of the airfoil profile and a horizontal line.  

To do this, we need to compute the air pressure using Bernoulli’s law:  
\(P = P_s + P_d\) with \(P_d = \tfrac{1}{2}\,\rho V^2\), where \(P_s\) is the static pressure, \(P_d\) the dynamic pressure, \(\rho\) the air density, and \(V\) its speed.  

Pressure variations are only linked to variations in air speed, since we assume that \(P\) is constant over the study area.  

After modeling the laminar flow around the airfoil profile and defining streamlines parameterized by \(\lambda\), we compute the airspeed at each point using the inverse relationship between streamline length and speed. This follows from the principle that the travel time is constant for all streamlines from the leading edge to the trailing edge.

Our implementation produces a refined airfoil geometry and a pressure map that illustrates the expected aerodynamic behavior. The pressure field shows:

- A low-pressure region (in blue) above the airfoil where the flow accelerates.
- A high-pressure (in red) region below the airfoil where the flow is slower.
- The resulting pressure difference is what explains the lift generated by the lift force that maintains the plane in the air.

The figure below was generated directly from the pipeline (cubic splines + numerical integration + Bernoulli-based pressure computation) and it showcases aerodynamics fundamental priciples

![Pressure map around the airfoil](figures/pressure_map.png)*Pressure map around the airfoil*

