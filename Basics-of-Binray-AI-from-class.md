$$
\hat{y} = \sigma(w^T x + b) 
$$

where

- $\hat{y}$ is the predicted output (a single number representing the probability of the input belonging to the positive class)
- $\sigma$ is the sigmoid function
- $w$ is the weight vector of the model
- $x$  is the input vector
- $b$ is the bias term

This is where we get to the gaussian to determine a distribution that I will use later to create a more faster blur 

$$
w^* = argmax_w \sum_{n=1}^N t^nlogy^n + (1-t)^n log (1-y^n) 
$$

okay,... entrpy losss here it not really necessary cause it's basically a agreeing we will loose some date of have some wrong data at the edge 

here is the example of what I am doing for the nieve one but .. average instead of a multiplication .. well! i mean it's average cause I added a normalization step. to keep things between 0-255 but in nural network we are trying to still preserve as much data as possible for the next layer.. don't worry about that now 

this is just a good explanation of what the thought process was and where it came from. 
![Conv2d ](https://miro.medium.com/v2/resize:fit:1400/0*A0hPszjXFj1S2FZ6.png)
