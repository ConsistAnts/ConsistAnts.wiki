## Samples strings

```
start toll toll toll toll toll toll toll toll toll toll toll toll
start toll toll toll toll toll toll toll
start toll toll toll toll toll toll lost
start toll toll toll toll
start toll toll toll toll
start toll toll toll lost lost
start toll toll lost lost lost lost lost lost lost lost
start toll toll lost
start toll lost lost lost lost lost lost lost lost lost lost lost lost lost lost lost lost lost lost lost
start toll lost lost lost lost lost lost lost lost
start toll lost lost lost lost lost lost lost
start toll lost lost
start toll lost
start toll lost
start toll lost
start toll won won won won won won won won won won won won won won won won won won won won won won won won won won won won
start toll won won won
start won won won won won won won won won won won won won won won
start won won won won won
start won
start won
```


## 1. Blockwise grouped sample strings
* alphabetically sorted by event names
* e denotes the empty word

We group the samples strings by unifying sequences of the same symbols into block letters.

```
[start] [toll,toll,toll,toll,toll,toll,toll,toll,toll,toll,toll,toll]   e
[start] [toll,toll,toll,toll,toll,toll,toll]                            e
[start] [toll,toll,toll,toll,toll,toll]                                 [lost]
[start] [toll,toll,toll,toll]                                           e
[start] [toll,toll,toll,toll]                                           e
[start] [toll,toll,toll]                                                [lost,lost]
[start] [toll,toll]                                                     [lost,lost,lost,lost,lost,lost,lost,lost]
[start] [toll,toll]                                                     [lost]
[start] [toll]                                                          [lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost,lost]
[start] [toll]                                                          [lost,lost,lost,lost,lost,lost,lost,lost]
[start] [toll]                                                          [lost,lost,lost,lost,lost,lost,lost]
[start] [toll]                                                          [lost,lost]
[start] [toll]                                                          [lost]
[start] [toll]                                                          [lost]
[start] [toll]                                                          [lost]
[start] [toll]                                                          [won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won,won]
[start] [toll]                                                          [won,won,won]
[start] [won,won,won,won,won,won,won,won,won,won,won,won,won,won,won]   e
[start] [won,won,won,won,won]                                           e
[start] [won]                                                           e
[start] [won]                                                           e
```

## 2. Generalization of the alignment

* `x^n` denotes n repetitions of x
* `\` denotes a line-break

Given the blockwise grouped sample string, we can infer the following regular expression:
 
```
start \
(toll^12 | toll^7 | toll^6 | toll^4 | toll^3 | toll^2 | toll | won^15 | won^5 | won) \
(e | lost^19 | lost^8 | lost^7 | lost^2 | lost | won^28 | won^3)
``` 

If we consider the numbers of occurence of a block letter in a fixed column, we can also build a stochastic regular expression:

```
start[21] 
(toll^12[1] | toll^7[1] | toll^6[1] | toll^4[2] | toll^3[1] | toll^2[2] | toll[9] | won^15[1] | won^5[1] | won[2]) 
(e[8] | lost^19[1] | lost^8[2] | lost^7[1] | lost^2[2] | lost[5] | won^28[1] | won^3[1])
```

## 3. Consider repetitions / loops

The regular expression in 2 can be further generalized by unifying the block letters by generalizing their multiplicity.

```
start (toll+ | won+) (e | lost+ | won+ )
```


> **Sidenote:** As proposed in [1] we can also generalize this in a looser way by considering lower bounds for mulitplicity in the case of `won`in the last block:

> `start (toll+ | won+) (e | lost+ | (won^2 won+) )`

> Note how the last part of the expression now requires at least 3 occurences of `won`. `start toll won` isn't part of the language anymore.

> This is feasible, since our set of sample strings doesn't contain an instance where there is only a single `won` in the last block. Therefore it would be valid to assume that there is no such word in the language.
> However, this makes our inferred language less general and possibly too specific. Overfitting is undesirable.

The regular expression is equivalent to the following NFA:

![](https://user-images.githubusercontent.com/17903049/28465366-c5c8737e-6e28-11e7-9a17-dde754f0972c.png)

We can see, that the word `start won lost` is in our language. Although this might seem incoherent with our given sample set (`won` is not once followed by `lost`), this is a side-effect of this alignment-based approach. ("Aligned pieces of words are considered to be interchangeable." [1])

> **Sidenote:** This property is of special interest to us since we consider using a footprint-matrix based approach for consistency checking. Footprint-matrices only operate on a directly-followed-by relation. Later on, this might pose a problem.

### Generalizing the stochastic regular expressions

I propose the following method to extend this step for SREs:

We compare the number of instances of single repetition of a block letter [x^1] to the number of all instances of a block-letter. (Number of sample strings with [x^n] for any n in the column)

Let `#([x^n])` denote the number of sample strings that have the given block letter in the current column, where `#([x^n]), n > 0` can also be denoted as `#([x])`.

The probability of a repetition in our regular expression would then be given by 

	P([x^1]) = #([x^1]) / #([x]), probability that [x] is only repeated once
	P(Multiple repetitions of [x]) = 1 - P([x^1]), n >= 1

Let's consider the case of the block letter `[toll]` in the second column. 

The following sub-expression of the SRE from step 2 is what we would like to generalize:

```
toll^12[1] | toll^7[1] | toll^6[1] | toll^4[2] | toll^3[1] | toll^2[2] | toll[9]

```

In this case we have 9 instances of `[toll^1]` compared to 17 instances `[toll^n] for any n`. This means the probability of repeating `toll` more than once is roughly 47% (=8/17).

Doing that in all cases of multiplicity we get:

```
start 
(toll+[.47] [17] | won+[.5] [4]) 
(e [8] |  lost+[.45] [11] | (won+)[1.0] [2])
```

#### Problem with this method

Consider there is one more sample string in addition to the sample data given above. Namely, this (already block-wised aligned) sample string is:


`[start] [toll,toll,toll] [won, won, won] [toll]` (1)


After applying step 2 of our method to this new set of sample strings we get the SRE:

```
start[22] 
(toll^12[1] | toll^7[1] | toll^6[1] | toll^4[2] | toll^3[2] | toll^2[2] | toll[9] | won^15[1] | won^5[1] | won[2]) 
(e[8] | lost^19[1] | lost^8[2] | lost^7[1] | lost^2[2] | lost[5] | won^28[1] | won^3[2]) 
(toll[1] | e[21])
```

We now go on and apply step 3 using the proposed handling for multiplicity.

```
start 
(toll+[.5] [18] | won+[.5] [4]) 
(e [8] | lost+[.41] [11] | won+[1.0] [2])
(e[21] | toll)
```

The issue lies in the third line of this SRE. We define a probability of 100% for the repetition of won (`won+[1.0]`). However, this means, that the newly introduced sample string (1) is not part of our learned language. 

In general the problem occurs in cases where there is no instance of a single repetition of a block letter. For our sample set, this is the case for won in the third column. 

From the sample set, we only know of two instances of `[won^3]` and one instance of `[won^28]`. We have to assume, that in every case, there is more than only one repetition of `won`. Thus, we conclude, that the probability of repetition of won+ must be 100%.


### Considering a lower bound for repetition

The problem we face could be solved by considering a lower bound for repetition. That is that we design the learned language so, that it only contains words with a minimum number of repetitions of a specific letter in that column. 

In the previous example, we were considering the block letter `won` in the third column which of we only had the two sample instances `[won^3]` and `[won^28]`.

With our first method this would be generalized to `won+[1.0]`. Ignoring the troublesome probability of `1.0` the basic assumption is the following: If we see any number of repetitions of a block letter, our language accepts any word with any repetition of this letter in that column.

By considering a lower bound for repetitions, the learned language will be more specific, however, it will solve our problem regarding repetition probabilities.

Given the sub-sample strings `[won^3]` and `[won^28]`, the proposition would be to learn the following SRE from this: `won won won+[0.5]`. The probability of repeating the last `won` is given by the following proportions:

	P(Repetition of won) = #[x^n, n=3] / #[x] = 1 / 2 = 0.5

Given that 3 is the smallest number of repetitions that we have observed in the sample strings.

According to this modified method our learned SRE for the original sample strings would be:

	start 
	(toll+[.47] [17] | won+[.5] [4]) 
	(e [8] |  lost+[.45] [11] | (won won won+[.5]) [2])
	
For the modified sample strings with the additional column, we get:

	start 
	(toll+[.5] [18] | won+[.5] [4]) 
	(e [8] | lost+[.41] [11] | (won won won+[.5]) [2])
	(e[21] | toll)

## References
[1] Algorithms for learning regular expressions from positive data, Henning Fernau

[2] Finite State Machine Designer (Used to create the automata graphs), http://madebyevan.com/fsm/