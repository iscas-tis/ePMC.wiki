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

## Further References

## FAQ