# Method Self-Organization or Re-construction
Open-ended Code Self-Organization is a reconstruction function of methods using Generative Models.
## Definition
Reconstruction definition: give a context and assuming missing information from a system, the algorithm or procedure tries to recover the missing information by using statistical inference (generative models) and context information. 

1 method ----> method! 

## Methodology 
1.  Take an original method and remove _g_ consecutive tokens from it. g is a number less than the number of tokens per method. 
for i in list add(i) [1 bit] ---> for __ __ list add (i) [0.5 bit]
* Different ways of inducing missing information:
a) It could be intelligent as in identifying buggy code and remove them
b) Random inductions: We can compute g according to a measure of information. In other words, we reduce the information of all the methods following a threshold. 
2. Using a GA to generate tokens for the missing parts. Each operator would be a code generator. For instance, Gen_LSTM, Gen_Tran, Gen_RNN, Gen_GRU. Operators are trained code generators 
Chromosama: [variation 1 method, variation 2 method,  ]
1 indv [for __ __ list add (i), for i __ list add (i), for __ in list add (i)] [fitness: 0.3]
2 indv []
The population is the same method for regenerative purposes 

## Fitness Levels
- Syntactic
- Semantic and Syntactic
- Semantic, Syntactic, Unit test
- 

3. Evolve method solutions
with Gen_LSTM: for 'x' 'to' list add(i) [fitness: 1]
with Gen_Tran: for 'x' 'in' list add(i) [fitness: 0.8] 
with Gen_Tran: for 'a' 'in' list add(i) [fitness: 0.7]  

Genetic Operators:
- Deletions + Generation (conservative or same len)
- Insertion + Deletion + Generation (non-conservative)
- Crossover 


Evaluation
- Information content of the converged methods
- Semantically different of converged methods.