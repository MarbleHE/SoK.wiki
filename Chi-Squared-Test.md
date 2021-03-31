# Task
The Χ<sup>2</sup> or chi-squared tests are common statistical tests.
For our application, we specifically consider Pearson's Goodness-of-Fit test
as it can be used to test for deviation from the Hardy-Weinberg equilibrium in Genome Wide Association Studies (GWAS).

We split the computation into a polynomial part on the server and a final set of divisions on the client, 
as proposed by [Lauter et al](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/genomics.pdf).
First, the server receives the encrypted genotype counts N<sub>0</sub>, N<sub>1</sub>, N<sub>2</sub>
then it computes α, (β<sub>i</sub>)<sub>i=0,1,2</sub> as follows:  
α = (4N<sub>0</sub> N<sub>2</sub> - N<sub>1</sub><sup>2</sup>)<sup>2</sup>  
β<sub>1</sub> = 2(2N<sub>0</sub>+N<sub>1</sub>)<sup>2</sup>  
β<sub>2</sub> = (2N<sub>0</sub>+N<sub>1</sub>)(2N<sub>2</sub>+N<sub>1</sub>)  
β<sub>3</sub>= 2(2N<sub>2</sub>+N<sub>1</sub>)<sup>2</sup>  
 and returns the encrypted results to the client.
Decrypting these, the client can compute the test statistic as  
Χ<sup>2</sup> = α/2N ( 1/β<sub>1</sub> + 1/β<sub>2</sub> +  1/β<sub>3</sub>).
While we consider the genotype counts as inputs, a more realistic deployment scenario 
would see the server calculate these over an encrypted genomic database.
# Implementation in Tools

## Cingulata

As the input circuit is already multiplicative depth-optimized, Cingulata's optimizations cannot improve the circuit.
Instead, the *optimized circuit* has a larger multiplicative depth (38 instead of 16), although also significantly less
expensive AND gates (277 instead of 1698).

```
Input circuit
	x depth 16, x gates 796, + gates 1698               <-- Original circuit
Executing optimization command ""
	x depth 15, x gates 576, + gates 1286 *
Executing optimization command "resyn2"
	x depth 40, x gates 894, + gates 326
Executing optimization command "resyn2rs"
	x depth 35, x gates 903, + gates 297
Executing optimization command "recadd3;resyn2rs"
	x depth 38, x gates 2770, + gates 277               <-- optimized circuit
```

## SEAL-BFV

If you are compiling on Apple M1 (arm64) add the following to your ```CMAkeLists.txt``` before the line ```project(eval_benchmark)```:
```
SET(CMAKE_OSX_ARCHITECTURES "arm64" CACHE STRING "Build architectures for Mac OS X" FORCE)
```

## SEAL-BFV-SIMD

## TFHE

## EVA
See https://github.com/MarbleHE/SoK/blob/master/EVA/source/chi_squared/chi_squared.py