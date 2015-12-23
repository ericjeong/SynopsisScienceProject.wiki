# Basics
* f: N^k -> N^l is computed by a CRN _C_ if:
  - exists input species X1, ..., Xk
  - exists outupt species Y1, ..., Yl
  - s.t., if _C_ is initialized with x1, ..., xk copies of X1, ..., Xk, then it's guaranteed to reach a configuration in which the counts of Y1, ..., Yl are described by the vector f(x1, ..., xk) and these counts never again change
