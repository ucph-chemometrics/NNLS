# Non-negativity constrained least squares regression - NNLS

The following two files are fast versions of the M-file NNLS supplied by Mathworks.

The files given here are modifications of the NNLS m-file to ease comparison. Our own implementations were used in the paper referenced below.

The file FNNLS corresponds exactly to NNLS except it requires crossproducts of X and y as input instead of X and y. FNNLS corresponds to the algorithm FNNLSa in Bro & de Jong, J. Chemom., 1997, 11, p. 393

The file FNNLSB corresponds to NNLS but requires additional input, namely the index set defining which constraints are initially active and which are passive. This is helpful for speeding up in iterative algorithms where similar problems are solved numerous times. FNNLSB corresponds to the algorithm FNNLSb in Bro & de Jong, J. Chemom., 1997, 11, p. 393.

>**Associated paper**
>
>Bro, R.; De Jong, S. A fast non-negativity-constrained least squares algorithm. *Journal of Chemometrics* 1997, *11*, 393-401. DOI: [https://doi.org/10.1002/(SICI)1099-128X(199709/10)11:5<393::AID-CEM483>3.0.CO;2-L](https://doi.org/10.1002/(SICI)1099-128X(199709/10)11:5<393::AID-CEM483>3.0.CO;2-L)
>
>Please cite our work if you use this tool.
