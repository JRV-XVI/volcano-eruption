# Volcano Eruption Projectile Simulation

## Overview

This project focuses on simulating the trajectory of projectiles expelled by a typical volcano using computational tools and calculations based on fundamental physical principles. The main objective is to create an accurate and detailed representation of these projectile trajectories, taking into account factors such as size, mass, initial velocity, and possible launch angles.

## Objectives

- Create precise simulations of volcanic projectile trajectories
- Develop interactive tools for parameter modification and real-time visualization
- Apply advanced numerical methods to account for air resistance
- Provide mathematical interpretations and analysis of the results
- Enable virtual experimentation with various eruption scenarios

## Tools and Technologies

### Microsoft Excel
- Initial modeling and data visualization
- Basic trajectory calculations
- Data analysis and curve fitting

### MATLAB
- Advanced simulation environment with interactive parameter control
- Real-time trajectory visualization
- Implementation of the Verlet method for enhanced accuracy
- Dynamic parameter modification capabilities

## Methods

### Verlet Method Implementation
The project employs the **Verlet method** in MATLAB to consider air resistance in projectile motion, adding an additional level of precision to our simulation. This numerical integration technique provides:

- More accurate trajectory calculations
- Better handling of air resistance forces
- Improved stability for long-duration simulations

### Key Features

- **Interactive Parameter Control**: Users can modify key parameters such as:
  - Initial velocity
  - Launch angle
  - Projectile mass and size
  - Environmental conditions

- **Real-time Visualization**: The simulation displays trajectory evolution in real-time as parameters are adjusted

- **Data Analysis**: Comprehensive analysis of obtained data with curve fitting and mathematical interpretations

- **Scenario Exploration**: Easy exploration of different launch scenarios and their outcomes

## Applications

This project provides a versatile tool for:
- Understanding projectile behavior in volcanic eruption situations
- Contributing to knowledge in volcanology and ballistics
- Facilitating virtual experimentation with diverse scenarios
- Educational purposes in physics and earth sciences

## Project Structure

- `simulation.mlx`: Main MATLAB Live Script containing the simulation code
- `README.md`: Project documentation

## Getting Started

1. Open MATLAB
2. Load the `simulation.mlx` file
3. Run the simulation and experiment with different parameters
4. Observe real-time trajectory changes and analyze results

## Contributing

This project is part of an academic study in motion modeling. Contributions and improvements are welcome to enhance the simulation accuracy and user experience.