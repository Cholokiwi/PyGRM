# PyGRM
Computation of genomic relationship matrices in Python using CPU and GPUs

## Install

From this folder:

    pip install PyGRM-0.1.0.zip            


`gpu=True` needs CUDA 13: a Turing or newer GPU (compute capability 7.5+; Maxwell, Pascal and Volta
are not supported) and NVIDIA driver 580 or newer. If the CUDA 13 toolkit is not installed, run
`pip install "cupy-cuda13x[ctk]"` to get its libraries from PyPI. Current CuPy releases need Python 3.11 or
newer. If an older CuPy is installed, remove it first (`pip uninstall cupy-cuda12x`), because
the two conflict. Without a usable GPU the run continues on the CPU and says so in the log.

## PyGRM.grm

Builds a genomic relationship matrix from PLINK 1 files (.bed/.bim/.fam) and writes it to disk.

    from PyGRM import grm

    res = grm.make_grm("data/geno", "grm/geno", maf=0.01, geno=0.1, cutoff=0.05)
    print(res.grm_path, res.n_samples, res.n_snps)

It writes `grm/geno.grm.gz` (lines `i j g`), `grm/geno.grm.id` and `grm/geno.log`. With
`out_format="bin"` the matrix is a GCTA-style `grm/geno.grm.bin` instead. Bad options or input raise
`grm.GrmError`.

The command line takes several options:

    pygrm --bfile data/geno --out grm/geno --maf 0.01 --geno 0.1 --cutoff 0.05
    python3 -m PyGRM.grm --help

## Tests

    pip install "PyGRM-0.1.0.zip[test]" && pytest
