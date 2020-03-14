## Some Package Tips

### R Searching

#### R Base search functions

* R Base functions
  - help(modifyList),  ?'if', package?formattable
  - help.search("gam"), ??"robust regression" -- topics
  - apropos("glm") -- fuzzy search in attached libraries

* Package **sos**: searches contributed R packages  
  e.g., `findFn(string = "knapsack")`

* [MarkMail](https://markmail.org/) searches newsgroups  
  e.g., `tensorflow -keras list:org.r-project.r-help`

* Search [METACRAN](https://github.com/cran) or 
  the [RDocumentation](https://www.rdocumentation.org/) server

* Search the [CRAN Task Views](https://cran.r-project.org/web/views/) !

#### Package 'packagefinder'

* Package **packagefinder**: searches packages on CRAN  
  package name, short and long description  

```r
findPackage(c("keras", "tensorflow"), mode = 'or')
```
|  SCORE | NAME   | DESC_SHORT                                     |
|--------|--------|------------------------------------------------|
|  100.0 | kerasR | R Interface to the Keras Deep Learning Library |
|   64.7 | keras  | R Interface to 'Keras' |
|   21.1 | tensorflow | R Interface 'to 'TensorFlow |
|    9.2 | tfio   | R Interface to 'TensorFlowIO' |
|    ... |        |  |

#### Package 'pkgsearch'

* Package **pkgsearch**: searches packages on METACRAN

```r
pkg_search("augmented lagrangian")
```
```
- "augmented lagrangian" ---------------------------- 75 packages in 0.021 seconds -
  #     package      version  by                   @ title                          
  1 100 alabama      2015.3.1 Ravi Varadhan       5y Constrained Nonlinear Optimi...
  2  24 laGP         1.5.5    Robert B. Gramacy   5M Local Approximate Gaussian P...
  3  18 BTdecayLasso 0.1.0    Yunpeng Zhou        2y Bradley-Terry Model with Exp...
  4  16 AMIAS        1.1.0    Canhong Wen         1y Alternating Minimization Ind...
  5  15 optiSolve    0.1      Robin Wellmann      3y Linear, Quadratic, and Ratio...
  6  13 RMKL         1.0      Christopher Wilson 10M Multiple Kernel Learning for...
```

```r
ps() ... more()     # more details
```

----
