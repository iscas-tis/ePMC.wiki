## Get ePMC

To obtain our model checkers, you can either

- Build it yourself following our [**guide**](./Build-ePMC-under-Debian-based-Linux-Distributions)
- Download our [**pre-built packages**]()

## A Knuth-Yao dice program
This is a simple probabilistic algorithm due to Knuth and Yao [KY76]. The program depicted in the following picture formulates a 6-sided die with a fair coin. The algorithm starts from step the circle s<sub>0</sub>, at every step a coin is tossed and there is 50% chance of taking each of the two possible choices. The algorithm terminates when you reach one of the values for the die on the bottom.

![](pics/dice.png)

Above procedure can be easily modeled by PRISM language in the following. We only need two variables, namely s and d. The value of s represents that the current state we are at and the value of d indicates the tossed face of the dice we get.
```c
dtmc

module dice

	// local state variable
	s : [0..7] init 0;
	// value of the dice
	d : [0..6] init 0;

	[] s=0 -> 0.5 : (s'=1) + 0.5 : (s'=2);
	[] s=1 -> 0.5 : (s'=3) + 0.5 : (s'=4);
	[] s=2 -> 0.5 : (s'=5) + 0.5 : (s'=6);
	[] s=3 -> 0.5 : (s'=1) + 0.5 : (s'=7) & (d'=1);
	[] s=4 -> 0.5 : (s'=7) & (d'=2) + 0.5 : (s'=7) & (d'=3);
	[] s=5 -> 0.5 : (s'=7) & (d'=4) + 0.5 : (s'=7) & (d'=5);
	[] s=6 -> 0.5 : (s'=2) + 0.5 : (s'=7) & (d'=6);
	[] s=7 -> (s'=7);

endmodule
```

## Further References

## FAQ
