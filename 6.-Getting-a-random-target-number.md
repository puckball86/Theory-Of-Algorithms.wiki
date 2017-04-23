## Getting a random target number

I initially thought that if i generated a random target number i could aim to try get my program to equate all possible combinations of numbers and operators to accomplish this. The code I used to get a random target number was as follows:

    (define (rand) (displayln(random 101 999)))
	(define trgtNum(rand))
	trgtNum