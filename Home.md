Welcome to the SoK wiki 👋
This wiki accompanies the paper [SoK: FHE Compilers & Optimizations](https://) and provides additional notes and remarks on the investigated tools.
The FHE compilers and optimizations considered are summarized following:


| Tool/Technique                                                                                                                   | Code                                                        | License    |
| -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- | ---------- |
| ALCHEMY [:page_facing_up:][ALCHEMY:Paper]                                                                                        | [GitHub][ALCHEMY:Code]                                      | GPL-3.0    |
| Cingulata<sup id="a1">[1](#f1)</sup> [:page_facing_up:][Cingulata:Paper] (incl. CinguParam [:page_facing_up:][CinguParam:Paper]) | [GitHub][Cingulata:Code], [GitHub][CinguParam:Code]         | CeCILL-C   |
| Cingulata (incl. CinguParam) + Multi Start [:page_facing_up:][MultiStart:Paper]                                                  | *closed source*                                             | --         |
| Cingulata (incl. CinguParam) + Cone Rewriting [:page_facing_up:][ConeRewriting:Paper]                                            | *closed source*                                             | --         |
| Cingulata (incl. CinguParam) + Lobster [:page_facing_up:][Lobster:Paper]                                                         | [ACM DL](https://dl.acm.org/do/10.1145/zenodo.3756609/abs/) | free       |
| EVA [:page_facing_up:][EVA:Paper]                                                                                                | *closed source*                                             | --         |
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
[nGraph-HE:Paper]: https://dl.acm.org/doi/10.1145/3310273.3323047
[nGraph-HE:Code]: https://github.com/IntelAI/he-transformer
[nGraph-HE2:Paper]: https://dl.acm.org/doi/10.1145/3338469.3358944
[Ramparts:Paper]: https://dl.acm.org/doi/10.1145/3338469.3358945
[SEALion:Paper]: https://arxiv.org/pdf/1904.12840.pdf

Questions and suggestions about this work should be publicly raised in the repository's [issue tracker](https://github.com/MarbleHE/SoK/issues). 
PRs containing extensions or corrections are welcome!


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