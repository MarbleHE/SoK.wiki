# Task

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

## SEAL-BFV-SIMD

## TFHE
