## Import dataset 

We will use GSS 2021 dataset: [shared drive](https://drive.google.com/open?id=1Y2bzJKcOvz2FkDjsWJj26MEJYJM_wzI-&usp=drive_fs). 

I will use posit.cloud, but you can use any R environment you prefer. 

Install the package: 

```
install.packages("rio")
install.packages("dplyr")
install.packages("ggplot2")
```

Now you have installed the package, you can use the data. 

```
library(rio)
GSS2021 <- import("GSS2021.dta")
```

To re-order the variables in the alphabetical order: 

```
library(dplyr)
GSS2021 <- GSS2021 %>% select(sort(names(.)))
```

## Replace values of a variable

Here, we want to understand the probability of an individual to support for abortion for any reason, which I will call "pro-choice" in this tutorial. As you may remember, the variable `abany` has two values 
* 1: Yes, I support abortion if the woman wants it for any reason.
* 2: No, I don't support abortion if the woman wants it for any reason. 

<p align="center"><img src="https://github.com/SerenaYKim/pa765-2024s/blob/master/img/02/00.png" width="280"></p>

Because I want to obtain the "probability" of one being "pro-choice", I will replace the value 2 with 0: 

```
GSS2021 <- GSS2021 %>%
               mutate(abany = ifelse(abany == 2, 0, abany))
```
Now you can see the variable `abany` takes 0 or 1: 

```
frequency_table <- table(GSS2021$abany, useNA = "no")
frequency_table
```

## Creating a scatter plot with the `geom_jitter`

```
library(ggplot2)
ggplot(GSS2021, aes(x = age, y = abany)) +
    geom_jitter(width = 0.02, height=0.02) +
    labs(x = "Age", y = "Supporting Abortion for Any Reason (1=Support)")
```

If you want to remove missing values and create a subset: 

```
GSS2021_filtered <- GSS2021[complete.cases(GSS2021$age, GSS2021$abany), ]
```

## Fit a logit model 

One predictor: 
```
logit_model <- glm(abany ~ age,
data=GSS2021,
family=binomial(link="logit"))
```

Multiple predictors: 
```
logit_model <- glm(abany ~ age + dems,
data=GSS2021,
family=binomial(link="logit"))
```

To print out the results: 

```
summary(logit_model)
```

## Creating a dummy (dichotomous) variable

```
GSS2021 <- GSS2021 %>%
    mutate(dems = ifelse(polviews %in% 1:3, 1,
                         ifelse(polviews %in% 4:7, 0, NA)))
```

## Marginal effects

```
library(margins)
margins_model <- margins(logit_model, type="response", ylim=c(0,1))
summary(margins_model)
```

To create the plot: 

```
plot(margins_model)
```
<p align="center"><img src="https://github.com/SerenaYKim/pa765-2024s/blob/master/img/05/02.png" width="720"></p>
