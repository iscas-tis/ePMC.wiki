## Get ePMC

To obtain our model checkers, you can either

- Build it yourself following our guide [How-to-Build]()
- Download our [pre-built packages]()

## A Simple Example

```
dtmc

const double p=0.8;
const double q=0.2;
const int n = 140;

module main
  s: [-2..n+1] init 0;

  [b] (s=-1) -> (s'=-2);
  [a] (s=0) -> 1-q : (s'=-1) + q : (s'=1);
  [a] (s>0) & (s 1-p : (s'=0) + p : (s'=s+1);

endmodule
```

## A Knuth-Yao dice program
This program is from PRISM website.

```
dtmc

module dice

	// local state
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