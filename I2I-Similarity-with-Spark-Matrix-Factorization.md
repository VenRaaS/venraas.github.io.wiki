## U2I Matrix
* Raw weblog.
```
  (u1, i1)
  (u1, i2)
  (u1, i2)
  (u1, i4)
  (u1, i4)
  (u2, i3)
  (u2, i4)
  (u2, i4)
  (u2, i5)
  (u3, i2)
  (u3, i4)
  (u3, i5)
```

* User-item matrix **R**, which is derived from the raw log.

|    | i1 | i2 | i3 | i4 | i5 |
|----|----|----|----|----|----|
| u1 |1   |2   |    |2   |    |
| u2 |    |    |1   |2   |1   |
| u3 |    |1   |    |1   |1   |

## I2I Matrix




* I2I matrix is able to be computed by self-join SQL.

## Matrix Factorization
#### Why we needs Matrix Factorization?
Most of I2I similarity based method are filters, which filter out unqualified items from the co-occurrence list.

#### [Spark ALS](http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.mllib.recommendation.ALS)
```
val model = new ALS()
    .setRank(rank)
    .setIterations(nItr)
    .setLambda(lambda)
    .setImplicitPrefs(true)
    .run(i2i_rating) 
```
* Parameters 
  * rank - `> 60`, 100 with better result
  * lambda - `[1e-3, 1e-2, 1e-1]` 
  * iterations - `[10, 20]`, no more than 20 due to introduction of `java.lang.StackOverflowError`
## Reference
* [MATRIX FACTORIZATION TECHNIQUES FOR RECOMMENDER SYSTEMS](https://datajobs.com/data-science-repo/Recommender-Systems-%5BNetflix%5D.pdf)
* [Using Machine Learning on Compute Engine to Make Product Recommendations](https://cloud.google.com/solutions/recommendations-using-machine-learning-on-compute-engine)
* [Movie-recommendation, AMP Camp](http://ampcamp.berkeley.edu/big-data-mini-course/movie-recommendation-with-mllib.html)