Improving Deep Neural Networks: Hyperparameter tuning
========================================================

T
-----------------------------

Optimization algorithms
-----------------------

__Mini-batch gradient descent__
 - Vectorization allows you to efficiently compute on m examples. 
   + X = [x^(1) x^(2) ... x^(m)] / size: (n_x, m) 
   + Y = [y^(1) y^(2) ... y^(m)] / size: (1,   m)

 - Let's say that you split up your training set into smaller, little baby training sets and these baby training sets are called mini-batches.
   + X = [ X^{1} X^{2} ... X^{5000}] where X^{t}: x^(1) x^(2) ... x^(M), M: mini-batch size

> ※ ( ) 
> superscript round brackets x^(i) : i-th training sample    
> superscript square brackets z^[l] : l-th layer of the neural network    
> curly brackets X^{t} : t-th mini batches     


__Understanding mini-batch gradient descent__
 - Training with mini batch gradient descent
   + cost function J^{t} using just X^{t} Y^{t}
   + it should trend downwards, but it's also going to be a little bit noisier.

 - the parameters you need to choose is __**size of your mini batch**__
   + if mini-batch size = m : Batch gradient descent, (X^{1}, Y^{1}) = (X, Y) 
   + if mini-batch size = 1 : Stochastic gradient descent, but lose almost all your speed up from vectorization.
   + In practice : somewhere in between 1 and m, getting a lot of vectorization and making progress without needing to wait until you process the entire training set.
     * if small test set (m <= 2000) use batch gradient descent
     * typical mini-batch sizes would be anything from __**64 up to maybe 512**__ power of 2.
     * one last tip is to make sure that your mini-batch, all of your X^{t}, Y^{t} that fits in CPU/GPU memory.


__Understanding exponentially weighted averages (지수적 가중 평균)__ 
 - Exponentially weighted averages
   +