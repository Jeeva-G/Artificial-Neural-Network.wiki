## Welcome to the Artificial-Neural-Network wiki!

**NNs** - one of the most powerful learning algorithms

Here we focus on application of NNs for classification problems.

_There are two types of classifications,_
    
**Binary classification**
* 1 output (0 or 1)
* So single output node - value is going to be a real number
* _k = 1_, k is the number of nodes in output layer

**Multi-class classification**
* _k_ distinct classifications
* Typically k is greater than or equal to three
* If only two just go for binary
* _k_ number of nodes in the output layer

The basic building block of a NN is the neuron. The basic neuron is consists of a black box with weighted inputs and an output.

Note: _perceptron – neuron that classifies its inputs into one of two categories, basically the output of a neuron is clamped to either 1 or 0._

   
   ![Fig1](https://github.com/Jeeva-G/Artificial-Neural-Network/blob/master/perceptron.jpg). 

The black box section of the neuron consists of an activation function F(X), in our case its F(wSum – T) where wSum is the weighted sum of the inputs and T is a threshold or bias value. We’ll come back to the threshold value just now. The weights are initialized to some small random values and during training get updated. The weighted sum (wSum) is given below.

   ![Fig2](https://github.com/Jeeva-G/Artificial-Neural-Network/blob/master/wsum.jpg). 

Now for the function F, there are various functions that can be used for F; the most common ones include the step function and the sigmoid function. We will be using the sigmoid function in our BPN as its again the classical activation function. The sigmoid function and its derivative are defined as:

   ![Fig3](https://github.com/Jeeva-G/Artificial-Neural-Network/blob/master/sigmoid.jpg).

Note: _Now its very important to realize that the sigmoid function can never return a 0 or a 1 due to its asymptopic nature. So often its a good idea to treat values over 0.9 as 1 and under 0.1 as 0._

Let's do an example with an actual network to see how the process works. We’ll just look at one connection initially, between a neuron in the output layer and one in the hidden layer.

![Fig4](https://github.com/Jeeva-G/Artificial-Neural-Network/blob/master/NN_diag.png). 
                   
**Figure -** _a single connection learning in a Back Propagation network._

The connection we’re interested in is between neuron A (a hidden layer neuron) and neuron B (an output neuron)
and has the weight W<sub>AB</sub>. The diagram also shows another connection, between neuron A and C, but we’ll return to that later. The algorithm works like this: 

1. First apply the inputs to the network and work out the output – remember this initial output could be anything, as the initial weights were random numbers. 

2. Next work out the error for neuron B. The error is _What you want – What you actually get_, in other words: 

      **Error<sub>B</sub> = Output<sub>B</sub>(1-Output<sub>B</sub>)(Target<sub>B</sub> – Output<sub>B</sub>)**
 
     The _“Output(1-Output)”_ term is necessary in the equation because of the Sigmoid Function – if we were only using a threshold neuron it would just be _(Target – Output)_. 

3. Change the weight. Let _W<sup>+</sup><sub>AB</sub>_ be the new (trained) weight and _W<sub>AB</sub>_ be the initial weight. 

     **W<sup>+</sup><sub>AB</sub> = W<sub>AB</sub> + (Error<sub>B</sub> x Output<sub>A</sub>)**

     Notice that it is the output of the connecting neuron (neuron A) we use (not B). We update all the weights in the output layer in this way. 

4. Calculate the Errors for the hidden layer neurons. Unlike the output layer we can’t calculate these directly
(because we don’t have a Target), so we Back Propagate them from the output layer (hence the name of the algorithm). This is done by taking the Errors from the output neurons and running them back through the 
weights to get the hidden layer errors. For example if neuron A is connected as shown to B and C then we take the errors from B and C to generate an error for A. 

     **Error<sub>A</sub> = Output<sub>A</sub>(1 - Output<sub>A</sub>)(Error<sub>B</sub> W<sub>AB</sub> + Error<sub>C</sub> W<sub>AC</sub>)**

     Again, the factor _“Output (1 - Output)”_ is present because of the sigmoid squashing function. 

5. Having obtained the Error for the hidden layer neurons now proceed as in stage 3 to change the hidden layer weights. By 1. repeating this method we can train a network of any number of layers. 