Name: Suggala Prudhvi sai 

class id : 37 
***
# Linear Regression using TensorFlow 

***

Data Set / Description :- Boston Data set 

`
Notes
------
Data Set Characteristics:  
    :Number of Instances: 506 
    :Number of Attributes: 13 numeric/categorical predictive
    
    :Median Value (attribute 14) is usually the target
    :Attribute Information (in order):
        - CRIM     per capita crime rate by town
        - ZN       proportion of residential land zoned for lots over 25,000 sq.ft.
        - INDUS    proportion of non-retail business acres per town
        - CHAS     Charles River dummy variable (= 1 if tract bounds river; 0 otherwise)
        - NOX      nitric oxides concentration (parts per 10 million)
        - RM       average number of rooms per dwelling
        - AGE      proportion of owner-occupied units built prior to 1940
        - DIS      weighted distances to five Boston employment centres
        - RAD      index of accessibility to radial highways
        - TAX      full-value property-tax rate per $10,000
        - PTRATIO  pupil-teacher ratio by town
        - B        1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town
        - LSTAT    % lower status of the population
        - MEDV     Median value of owner-occupied homes in $1000's
`

       Choosen CRIM to predict MEDV using linear regression 

Train and Test data Division 

`trX,trY,tstX,tstY = train_test_split(data,labels , test_size=0.33, random_state=42)`

Number of epoch - 450

loss function - Euclidean distance 

optimizer - GradientDescent with learning rate 0.01 

Train error -


***


## Results 

optimal m - 

optimal intersect b - 

Test error -

##  plots 

1- optimal linear model with data 

2-Change between  W&b to optimal (W&b)