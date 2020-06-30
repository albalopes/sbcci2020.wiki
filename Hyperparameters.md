### Hyperparameters of Machine learning models used in our experiments.

In our work, we employed [Weka framework](https://waikato.github.io/weka-wiki/downloading_weka/)  as tool to build predictive models.
This framework has a collection of machine learning algorithms that can be used accordingly. From this collection, we select different implementations of regression algorithms, among which are linear regression implementation, neural networks, support vector machine,  k-nearest neighbor, naïve-bayes, rule-based algorithm and decision trees.

We setup each model with the following hyperparameters:
  
**LinearRegression:** 
weka.classifiers.functions.LinearRegression -S 0 -R 1.0E-8 -num-decimal-places 4

**RBFNetwork:**
weka.classifiers.functions.RBFNetwork -B 2 -S 1 -R 1.0E-8 -M -1 -W 0.1

**RBFRegressor:**
weka.classifiers.functions.RBFRegressor -N 2 -R 0.01 -L 1.0E-6 -C 2 -P 1 -E 1 -S 1

**MultilayerPerceptron:**
weka.classifiers.functions.MultilayerPerceptron -L 0.3 -M 0.2 -N 500 -V 0 -S 0 -E 20 -H a

**SMOreg:**
weka.classifiers.functions.SMOreg -C 1.0 -N 0 -I "weka.classifiers.functions.supportVector.RegSMOImproved -T 0.001 -V -P 1.0E-12 -L 0.001 -W 1" -K
    
**IBk:**
weka.classifiers.lazy.IBk -K 1 -W 0 -A "weka.core.neighboursearch.LinearNNSearch -A \"weka.core.EuclideanDistance -R first-last

**LWL:**
weka.classifiers.lazy.LWL -U 0 -K -1 -A "weka.core.neighboursearch.LinearNNSearch -A \"weka.core.EuclideanDistance -R first-last

**DecisionTable:** 
weka.classifiers.rules.DecisionTable -X 1 -S "weka.attributeSelection.BestFirst -D 1 -N 5"

**M5P:**
weka.classifiers.trees.M5P -M 4.0

**RandomTree:**
weka.classifiers.trees.RandomTree -K 0 -M 1.0 -V 0.001 -S 1