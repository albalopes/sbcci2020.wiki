In this study, we select 10 different regression algorithms among the most used in state-of-art :

* **LinearRegression (LR)**: this algorithm is an implementation of linear regression. It works by estimating coefficients for a line or hyperplane that best fts the training data;
* **RBFNetwork (RN)** and **RBFRegressor (RR)**: theses algorithm implements neural networks. It works measuring the inputs similarity to examples from the training set. Each neuron computes the Euclidean distance between the input and its prototype;
* ** MultilayerPerceptron (MLP)**: it is another algorithm that implements neural network. An MLP consists of at least three layers of nodes. Except for the input nodes, all nodes using a nonlinear activation function. MLP uses a technique called backpropagation for training; 
* **SMOreg**: implements the Support Vector Machine algorithm for regression;
* **Ibk**: this algorithm is an implementation of k-Nearest Neighbor (K-NN). It uses the Euclidean distance to calculate the distance between the instance and k neighbours;
* **LWL**: Naïve Bayes implementation. This algorithm assumes strong independence between the parameters of the data set, considering that the information represented by an attribute is not informative about any other;
* **DecisionTable (DT)**: rules based algorithm implementation. It finds frequent relationships or patterns between data sets and define a set of rules that collectively represent the knowledge captured by the system;
* **M5P**: Decision tree implementation. This technique works as ordinary decision tree with linear regression models at the leaves that predict the value of observations that reach the leaf. The nodes of the tree represent variables and branches represent split values;
* **RandomTree (RT)**: this is also a decision tree implementation. It considers K randomly chosen attributes at each node and performs no pruning.