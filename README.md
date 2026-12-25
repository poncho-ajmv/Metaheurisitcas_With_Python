# Metaheuristics for Optimization

*[Leer en español](README.es.md)*

## **Contributors**
- [Poncho_ajmv](https://github.com/poncho-ajmv)
- [rcardocg](https://github.com/rcardocg)
- [JoseEspanaD](https://github.com/JoseEspanaD)
- [LesterHernandez](https://github.com/LesterHernandez)
- [CrisIsaac-SH](https://github.com/CrisIsaac-SH)

The first three people to come to us and say what "ad hoc" means win some homemade cookies.
## Introduction
Metaheuristics are optimization strategies for complex problems where finding an exact optimal solution would be computationally expensive or inefficient. Unlike local search methods, metaheuristics explore the solution space more broadly and avoid getting trapped in local optima.

This repository contains implementations of several metaheuristics applied to optimization problems, including:
- **Tabu Search**
- **Simulated Annealing**
- **Genetic Algorithms**

## Implemented metaheuristics
### 1. Tabu Search
Tabu search improves solutions through local exploration, with mechanisms that prevent repetitive cycles and make the search more effective.
#### Key features:
- Uses a **tabu list** to avoid immediately going back.
- Explores neighboring solutions and temporarily allows moves to worse ones.
- Escapes local optima more easily.

### 2. Simulated Annealing
Simulated annealing is based on the cooling process of metals. It accepts suboptimal solutions in the early stages, which improves global exploration.

#### Key features:
- Controlled by a **temperature parameter** that decreases gradually.
- Accepts worse solutions at the beginning to avoid local optima.
- Uses a probability function to decide whether to accept new solutions.

### 3. Genetic Algorithms
Genetic algorithms (GA) imitate biological evolution through natural selection, crossover and mutation to improve solutions over generations.
#### Key features:
- Uses a **population of solutions** that evolves iteratively.
- Applies **selection, crossover and mutation** operators.
- Balances exploration and exploitation to improve solution quality.

## Applications
Metaheuristics are used in many fields, such as:
- **Route optimization**: Travelling Salesman Problem (TSP), logistics and transport.
- **Electronic circuit design**: minimizing movements in manufacturing.
- **Planning and scheduling**: assigning tasks and resources.

## Repository structure
- `busquedatabu.py` - Tabu Search implementation.
- `busquedatabunoresticciones.py` - Tabu Search implementation without constraints.
- `templadosimulado.py` - Simulated Annealing implementation without animation.
- `animaciontempladosimulado.py` - Simulated Annealing implementation with animation.
- `algorimtogentetico.py` - Genetic Algorithms implementation.
- `README.md` - This document.

## Usage
To run any of the implementations:
```bash
python script_name.py
```
Make sure you have the required dependencies installed.

## Resources
For more information, see:
- [Video about the Travelling Salesman Problem](https://www.youtube.com/watch?v=yGvYQYKdmeU)
- [Metaheuristics in optimization](https://www.youtube.com/watch?v=K88hTnzo-tI)

## Contributing
Contributions are welcome. You can send a _pull request_ with improvements or new implementations.


## License
This project is under the MIT license. You can use it freely for educational and research purposes.
