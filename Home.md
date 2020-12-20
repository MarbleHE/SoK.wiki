Welcome to the SoK wiki 👋
This wiki accompanies our paper [SoK: Fully Homomorphic Encryption Tools & Compilers](https://) (coming soon<sup>TM</sup>) and provides additional notes and remarks on the investigated tools.
The FHE compilers considered in the paper are summarized below. Items in **bold** are experimentally evaluated in this repository.

# Tools

## Libraries
| Library   | Code                                                        | Docs                                                                                                           | License      |
|-----------|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|--------------|
| concrete  | [GitHub](https://github.com/zama-ai/concrete)               | https://concrete.zama.ai/                                                                                      | AGPL-3.0     |
| FHEW      | [GitHub](https://github.com/lducas/FHEW )                   | --                                                                                                             | GPL-2.0+     |
| FV-NFLlib | [GitHub](https://github.com/CryptoExperts/FV-NFLlib)        | --                                                                                                             | GPL-3.0      |
| HEAAN     | [GitHub](https://github.com/snucrypto/HEAAN)                | --                                                                                                             | CC-BY-NC 3.0 |
| HElib     | [GitHub](https://github.com/homenc/HElib/)                  | https://homenc.github.io/HElib/                                                                                | Apache-2.0   |
| lattigo   | [GitHub](https://github.com/ldsec/lattigo)                  | --                                                                                                             | Apache-2.0   |
| PALISADE  | [Gitlab](https://gitlab.com/palisade/palisade-development ) | https://palisade-crypto.org/documentation/                                                                     | BSD 2-clause |
| SEAL      | [GitHub](https://github.com/microsoft/SEAL)                 | [Manual for older version](https://www.microsoft.com/en-us/research/uploads/prod/2017/11/sealmanual-2-3-1.pdf) | MIT          |
| TFHE      | [GitHub](https://github.com/tfhe/tfhe)                      | https://tfhe.github.io/tfhe/                                                                                   | Apache-2.0   |
| cuFHE     | [GitHub](https://github.com/vernamlab/cuFHE)                | --                                                                                                             | MIT          |
| nuFHE     | [GitHub](https://github.com/nucypher/nufhe)                 | https://nufhe.readthedocs.io/en/latest/                                                                        | GPL-3.0      |

## Compilers


| Tool/Technique                                                                                                                   | Code                                                        | License    |
| -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ---------- |
| ALCHEMY [:page_facing_up:][ALCHEMY:Paper]                                                                                        | [GitHub][ALCHEMY:Code]                                      | GPL-3.0    |
| Cingulata<sup id="a1">[1](#f1)</sup> [:page_facing_up:][Cingulata:Paper] (incl. CinguParam [:page_facing_up:][CinguParam:Paper]) | [GitHub][Cingulata:Code], [GitHub][CinguParam:Code]         | CeCILL-C   |
| Cingulata (incl. CinguParam) + Multi Start [:page_facing_up:][MultiStart:Paper]                                                  | *closed source*                                             | --         |
| Cingulata (incl. CinguParam) + Cone Rewriting [:page_facing_up:][ConeRewriting:Paper]                                            | *closed source*                                             | --         |
| Cingulata (incl. CinguParam) + Lobster [:page_facing_up:][Lobster:Paper]                                                         | [ACM DL](https://dl.acm.org/do/10.1145/zenodo.3756609/abs/), [GitHub](https://github.com/ropas/PLDI2020_242_artifact_publication) | free       |
| EVA [:page_facing_up:][EVA:Paper]                                                                                                | [GitHub][EVA:Code]                                             | MIT         |
| nGraph-HE [:page_facing_up:][nGraph-HE:Paper] [:page_facing_up:][nGraph-HE2:Paper]                                               | [GitHub][nGraph-HE:Code]                                    | Apache-2.0 |
| Ramparts [:page_facing_up:][Ramparts:Paper]                                                                                      | *closed source*                                             | --         |
| SEALion [:page_facing_up:][SEALion:Paper]                                                                                        | *closed source*                                             | --         |

<sup id="f1">1</sup> Previously known as Armadillo.

[ALCHEMY:Paper]: https://dl.acm.org/doi/abs/10.1145/3243734.3243828
[ALCHEMY:Code]: https://github.com/cpeikert/ALCHEMY
[Cingulata:Paper]: https://dl.acm.org/doi/10.1145/2732516.2732520
[Cingulata:Code]: https://github.com/CEA-LIST/Cingulata
[CinguParam:Paper]: https://eprint.iacr.org/2019/1402.pdf
[CinguParam:Code]: https://github.com/CEA-LIST/CinguParam/
[MultiStart:Paper]: https://eprint.iacr.org/2017/483.pdf
[ConeRewriting:Paper]: https://eprint.iacr.org/2019/963
[Lobster:Paper]: https://dl.acm.org/doi/pdf/10.1145/3385412.3385996
[EVA:Paper]: https://dl.acm.org/doi/abs/10.1145/3385412.3386023
[EVA:Code]: https://github.com/microsoft/EVA/
[nGraph-HE:Paper]: https://dl.acm.org/doi/10.1145/3310273.3323047
[nGraph-HE:Code]: https://github.com/IntelAI/he-transformer
[nGraph-HE2:Paper]: https://dl.acm.org/doi/10.1145/3338469.3358944
[Ramparts:Paper]: https://dl.acm.org/doi/10.1145/3338469.3358945
[SEALion:Paper]: https://arxiv.org/pdf/1904.12840.pdf

Questions and suggestions about this work should be publicly raised in the repository's [issue tracker](https://github.com/MarbleHE/SoK/issues). 
PRs containing extensions or corrections are welcome!

# Evaluation
## Evaluation Programs

The following table summarizes the programs that we use to evaluate the performance and compilation/optimization time of the considered tools.

<table>
<thead>
  <tr>
    <th rowspan="2">Algorithm</th>
    <th rowspan="2">Reference</th>
    <th colspan="3">Source (Paper)</th>
    <th colspan="4">Eval. Category</th>
    <th rowspan="2">Remarks</th>
  </tr>
  <tr>
    <td>Application</td>
    <td>Tool/Optimization</td>
    <td>Snippet/BB</td>
    <td>Binary</td>
    <td>Integer</td>
    <td>FP/CKKS</td>
    <td>NN/MVP</td>
  </tr>
</thead>
<tbody>
  <tr>
    <td>End-2-End CNN inference for non-trivial but not too deep model. CIFAR-10/MNIST</td>
    <td><a href="https://arxiv.org/pdf/1912.11951.pdf" target="_blank" rel="noopener noreferrer">EVA</a></td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>E.g., LeNet-5 or SqueezeNet.</td>
  </tr>
  <tr>
    <td>Logistic Regression inference: MNIST/CREDIT</td>
    <td>e.g. used in <a href="https://ieeexplore.ieee.org/document/9053729/" target="_blank" rel="noopener noreferrer">Phishing Classification</a></td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td></td>
  </tr>
  <tr>
    <td>CHI-Squared Test</td>
    <td><a href="https://eprint.iacr.org/2020/563.pdf" target="_blank" rel="noopener noreferrer">Secure GWAS</a></td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td></td>
  </tr>
  <tr>
    <td>Edit Distance</td>
    <td><a href="https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/HomEdit.pdf" target="_blank" rel="noopener noreferrer">Cheon et al. (2016)</a>, <a href="https://eprint.iacr.org/2015/965.pdf" target="_blank" rel="noopener noreferrer">Kim et al. (2015</a></td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td></td>
  </tr>
  <tr>
    <td>Kernel (e.g. Laplacian Sharpening Filter)</td>
    <td><a href="https://eprint.iacr.org/2019/988.pdf" target="_blank" rel="noopener noreferrer">Ramparts</a>, <a href="https://arxiv.org/pdf/1912.11951.pdf" target="_blank" rel="noopener noreferrer">EVA</a></td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td>Uses the <a href="https://github.com/CEA-LIST/Cingulata/tree/master/tests/bfv/kreyvium" target="_blank" rel="noopener noreferrer">Kreyvium</a> stream cipher.</td>
  </tr>
  <tr>
    <td>Cardiac Risk Factor</td>
    <td><a href="https://github.com/CEA-LIST/Cingulata/tree/master/tests/bfv/cardio" target="_blank" rel="noopener noreferrer">Cingulata</a></td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td></td>
  </tr>
  <tr>
    <td>Chebyshev Approx. of Sigmoid</td>
    <td><a href="https://eprint.iacr.org/2018/074.pdf" target="_blank" rel="noopener noreferrer">Kim et al. (2018)</a>, <a href="https://eprint.iacr.org/2020/563.pdf" target="_blank" rel="noopener noreferrer">Blatt et al. (2020)</a></td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td></td>
  </tr>
  <tr>
    <td>Compute p-th bit of the product of a and b (or similar)</td>
    <td><a href="https://eprint.iacr.org/2016/870" target="_blank" rel="noopener noreferrer">TFHE</a></td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td></td>
  </tr>
</tbody>
</table>


## Evaluation Metrics

In the paper, we define a set of metrics to compare the optimization techniques implemented in the compilers. 
The metrics that we consider are:

- Expressiveness<sup id="a2">[*](#f2)</sup>
  > The variety of programs that can be expressed using the tool.
- Accessibility/Usability<sup id="a2">[*](#f2)</sup>
  > The extent of available documentation, code comments, examples, and other user-oriented documentation.
- Capabilities<sup id="a2">[*](#f2)</sup>
  > The features of the tool (that are not necessarily related to the program's expressiveness).
- Performance/Speedup (run time) + memory consumption
  > Time and resource consumption while executing our benchmarking program.
- Compilation/Optimization time
  > Time required to build the program that can be executed afterwards.

Metrics marked by a star (<sup id="f2">*</sup>) do not require executing a program.
For full explanations of the criteria, please refer to the paper.

The following symbols are used to denote fulfillment of a criteria:

    ●  yes, supported
    ◐  partially supported (see paper)
    ○  no, not supported
    -  not applicable

### Basic Information

<table>
<thead>
  <tr>
    <th rowspan="2">Tool/Technique</th>
    <th colspan="4">Scheme</th>
    <th rowspan="2">Language (Bindings for)</th>
    <th rowspan="2">FHE Library</th>
  </tr>
  <tr>
    <td>BGV</td>
    <td>BFV</td>
    <td>CKKS</td>
    <td>CGGI</td>
  </tr>
</thead>
<tbody>
  <tr>
    <td>ALCHEMY</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>○</td>
    <td>Haskell</td>
    <td><a href="https://github.com/cpeikert/Lol" target="_blank" rel="noopener noreferrer">Λ ⚬ λ</a></td>
  </tr>
  <tr>
    <td>Cingulata<a href="https://www.tablesgenerator.com/html_tables#f1" target="_blank" rel="noopener noreferrer"> </a>(incl. CinguParam)</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td>C++</td>
    <td><a href="https://github.com/tfhe/tfhe" target="_blank" rel="noopener noreferrer">TFHE</a></td>
  </tr>
  <tr>
    <td>Cingulata (incl. CinguParam) + Multi Start</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td>C++</td>
    <td><a href="https://github.com/tfhe/tfhe" target="_blank" rel="noopener noreferrer">TFHE</a></td>
  </tr>
  <tr>
    <td>Cingulata (incl. CinguParam) + Cone Rewriting</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td>C++</td>
    <td><a href="https://github.com/tfhe/tfhe" target="_blank" rel="noopener noreferrer">TFHE</a></td>
  </tr>
  <tr>
    <td>Cingulata (incl. CinguParam) + Lobster</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>●</td>
    <td>C++</td>
    <td><a href="https://github.com/tfhe/tfhe" target="_blank" rel="noopener noreferrer">TFHE</a></td>
  </tr>
  <tr>
    <td>EVA</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>C++ (Python)</td>
    <td><a href="https://github.com/microsoft/SEAL" target="_blank" rel="noopener noreferrer">SEAL</a></td>
  </tr>
  <tr>
    <td>nGraph-HE</td>
    <td>○</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>C++ (Python)</td>
    <td><a href="https://github.com/Microsoft/SEAL" target="_blank" rel="noopener noreferrer">SEAL</a></td>
  </tr>
  <tr>
    <td>Ramparts</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>Julia</td>
    <td><a href="https://gitlab.com/palisade/palisade-release/" target="_blank" rel="noopener noreferrer">Palisade</a></td>
  </tr>
  <tr>
    <td>SEALion</td>
    <td>○</td>
    <td>●</td>
    <td>○</td>
    <td>○</td>
    <td>C++ (Python)</td>
    <td><a href="https://github.com/Microsoft/SEAL" target="_blank" rel="noopener noreferrer">SEAL</a></td>
  </tr>
</tbody>
</table>