### [Perceptron model](https://youtu.be/aiDv1NPdXvU)

1. Inputs
2. Weights
3. Bias
4. Output

A single Perceptron is similar to a neuron. The Axon of one neuron touches the Dendrites of another neuron, space between is called a synapse. A simple diagram would be multiple inputs (Dendrites) with an output (Axon), the inputs are numbers

<img src="https://cdn-images-1.medium.com/max/1200/1*SJPacPhP4KDEB1AdhOFy_Q.png" height="250">

The input values `in_n` belong to the vector `in`, the output is another new number. Each input is scaled by a weight `w_n` forming a vector `w`. A weight can be negative.

<img src="https://cdn-images-1.medium.com/max/1600/1*_Zy1C83cnmYUdETCeQrOgA.png" height="250">

The resultant number is then the dot product (sum of product of each element in each of the two arrays) of the weight and the inputs vectors.

There is also an activation function that is used before generating the output number.

<img src="https://www.oreilly.com/library/view/scikit-learn-cookbook-/9781787286382/assets/56833da2-8df6-4a37-a6cb-5133ddeda3c3.png" height="250"><img src="https://cdn-images-1.medium.com/max/1200/0*LaXMcr3mL9jQ183s" height="250">

The activation function is a threshold function, where it only produces a non zero output if the dot product of the weight and inputs is greater than a specified value.

Another input that goes into the neuron is the bias `b`, it has a constant value of one but the weight of the bias is a value in the range of `0 to 1`

### Purpose of Perceptron

The Perceptron forms a linear decision boundary.

<img src="http://mlpy.sourceforge.net/docs/3.5/_images/perceptron.png" height="250" />

A simple case with two inputs `x,y` and two weights `w_x = -0.5, w_y = 0.5` and `b=0`. The equation would then be. `x*w_x + y*w_y + b = 0` If we set this to zero then we have a straight line equation `y=mx+b`. For these values we get `y=x`. This means any values above the line will produce a value of 1. Whilst any values below the line will produce 0.

So any new point we add in at a new `x,y` position that hasn't been seen before will either be above or below the line and hence will be classified as a zero or a one. This works with higher dimensional spaces, in 3D this would forma plane any in 4D+ this would be a hyper plane that is difficult to visuals in 3D space.

Consider now the example of `b=0.5`, `w_x=0.5` `w_y=-1` the equation is then `x*w_x + y*w_y + b = 0` giving 0.5x - y + 0.5 = 0` this then gives `y=0.5x+0.5` or a gradient of `m=0.5` and an offset of `b=0.5`, so this forms a line that is shifted up the y axis by 0.5.

The major weakness of a single neuron is that it can not classify items between a curved decision boundary. This can be see in the above diagram where some blue points are in the wrong region and likewise for red. These points have been incorrectly classified.

### Perceptron Learning Algorithm
- \alpha: the learning rate
- w: weight vector
- t: target (0, 1): technically t sub i where i is the input vector as it is t for each sample.
- i: input vector
- p(i): Perceptron output (0 or 1): (also depends on the weights)

<img src="https://i.imgur.com/NcbcIlt.png" height="50" />

The larger the value of \alpha means bigger changes are made to the weights each time the learning algorithm updates. A value that is too larger will cause the values to oscillate back and forth without homing in on a solution. Some times \alpha is a function of time. The `\alpha(t-P(i))` is a scalar this forms an element-wise update to the corresponding weight vectors as shown in the equation above.
