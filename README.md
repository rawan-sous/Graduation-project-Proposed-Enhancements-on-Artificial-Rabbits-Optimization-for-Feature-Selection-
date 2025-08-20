Artificial Rabbits Optimization (ARO) with Enhancements

Artificial Rabbits Optimization (ARO) is a bio-inspired metaheuristic introduced in 2022, modeled on rabbits’ food-searching and predator-evading behaviors. While promising, the original ARO suffers from premature convergence, local optima trapping, and limited population diversity.

This project proposes enhancements to improve ARO’s robustness and scalability for feature selection tasks:

Adaptive dynamics applied to both energy decay and step-size equations.

Chaotic logistic map integrated into the step-size update for improved exploration.

Hybridization with Genetic Algorithm (GA) operators (crossover and mutation) to increase diversity and accelerate convergence.

The enhanced ARO was tested on ten high-dimensional biological datasets and evaluated using classification accuracy, number of selected features, fitness value, and computational efficiency. Results show the hybrid ARO significantly outperforms the original, providing a robust and scalable solution for real-world feature selection challenges.
