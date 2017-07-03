Welcome to the ISLR-Solution-Draft wiki!

# **Chapter 2 Statistical Learning**
## **Q1**
(a) A flexible statistical learning method is worse than an inflexible method, even though large sample size, due to the small number of predictors, the MSE will decrease a little bit with the increasing of model flexibility in the beginning, then variance will increase much faster than the decrease of bias.

(b) A flexible statistical learning method is worse than an inflexible method, large number of predictors means a more flexible model should fit the true function better, but due to small number of observations, these observations may also introduces a lot of noises. So a relatively inflexible model will be better.

(c) A flexible statistical learning method is better than an inflexible method. Relationship between the predictors and response is highly non-linear, which means that the increase of model flexibility will dramatically decrease the bias without variance increase too much.

(d) Non of the model will work, because the irreducible error is too high.

## **Q2**
(a) regression problem, inference, n=500, p=3(profit, number of employees, industry)

(b) classification problem, prediction, n=20, p=13(price charged for the product, marketing budget, competition price, and ten other variables)

(c) regression problem, prediction, n=weekly data for all of 2012, p=3(the % change in the US market, the % change in the British market, and the % change in the German market)

## **Q3**
(a) case 1: target: email spam or not - prediction
            predictors: email sender address, email title
    case 2: target: rain or not - prediction
            predictors: temperature, season, humidity, cloudy
    case 3: target: people going to buy the product or not - inference
            predictors: recommendation channel, recommend frequency, gender, age, income, expenses

(b) case 1: target: house price - prediction & inference
            predictors: house size, unit level, balcony or not, room number, toilet number, region
    case 2: target: product failure rate - inference
            predictors: supplier, environment parameters
    case 3: target: student score - inference
            predictors: gender, age, study hours, IQ, EQ, mom's highest degree, dad's highest degree

(c) case 1: target: find natural group of customers, based on different customers give them different product recommendation, could possibly increase their purchase probability
    case 2: target: find natural group of products, can recommend similar product to same user
    case 3: target: find natural group of credit card users, can be used in fraud detection. For users that unique to any group might be potential fraud case.


 ## **Q5**    
(a) very flexible approach can decrease the bias very quickly, to get closer to the real function faster, but it might overfit the data.
    very less flexible approach can keep the variance at a lower level, but if the real function is a very complex function, the bias might be too high, which means the less flexible model cannot represent the real function very well.

(b) if the increasing of model flexibility cause the MSE decrease dramatically, then a more flexible approach is preferable.

(c) if the increasing of model flexibility cause the MSE decrease a little bit then increasing very quickly, then a less flexible model is more preferable

 ## **Q6** 
(a) the biggest difference between parametric model and non-parametric model is that for parametric model, we need to assume a formula for function f, the we just need to estimate the formula parameters instead of the f. But for non-parametric model, we are trying to estimate f without any assumed formula, so it can be fitted in to a wider range of shapes.

(b) the advantage for parametric model is that it make the estimation problem much easier, cause estimate the formula parameter is much easier than find f.
    the disadvantage for parametric model is that if our formula assumption is very different from the true function, then we won't get a good result.
    the advantage for non-parametric model is that we don't need to make any formula assumption. They had the potential to accurately fit f a wider range of possible shapes of f.
    the disadvantage for non-parametric model is that estimate is not become any easier, compare to parametric model, we need much larger data size to train the model.

  ## **Q7**   
(a) * obs1: Euclidean distance = sqrt((0-0)^2 + (3-0)^2 + (0-0)^2) = sqrt(9)
*     obs2: Euclidean distance = sqrt((2-0)^2 + (0-0)^2 + (0-0)^2) = sqrt(4)
*     obs3: Euclidean distance = sqrt((0-0)^2 + (1-0)^2 + (3-0)^2) = sqrt(10)
*     obs4: Euclidean distance = sqrt((0-0)^2 + (1-0)^2 + (2-0)^2) = sqrt(5)
*     obs5: Euclidean distance = sqrt((-1-0)^2 + (0-0)^2 + (1-0)^2) = sqrt(2)
*     obs6: Euclidean distance = sqrt((1-0)^2 + (1-0)^2 + (1-0)^2) = sqrt(3)

(b) the prediction is Green, because K=1, so the model will find the obs with smallest distance which is obs5, then assign the color to the predicted obs.

(c) the prediction is Red, because K=3, so the model will find the 3 nearest obs based on Euclidean distance, which is obs2, obs5, obs6. The color for these 3 obs are Red, Green, Red. So it will pick the color with highest probability, which is Red.

(d) we expect the best value for K is small, because the smaller the K is, the more flexible the model is. Since the boundary is highly non-linear, so we can expect that the best value for K is small.