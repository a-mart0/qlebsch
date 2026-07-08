# qlebsch

Measure the Clebsch–Gordan coefficients on a quantum computer for any two spins $j_1 \otimes j_2$.

`qlebsch` implements a complete measurement protocol built from three primitives

1. **Dicke encoding**
2. **Total-spin phase estimation**
3. **Rotation interferometry**

The mathematical details supporting qlebsch is available in [METHODS.md](METHODS.md).

## Install

```bash
pip install -e .          # from this directory, or
pip install -e ".[dev]"   # + pytest, sympy
```

Requires Python >= 3.10, Qiskit >= 1.3, qiskit-aer.

## Quickstart

```python
from qlebsch.pipeline import CGExperiment

exp = CGExperiment(j1="3/2", j2=1, shots=8192, trotter_steps=8)
result = exp.run()            # runs, logs, and reconstructs
print(result.table_str())     # full signed CG table with uncertainties

# print blind quality certificates
print(result.diagnostics["orthogonality"]["worst_residual"])

# compare against the classical estimates via Racah's formula, if desired:
from qlebsch.validation import compare_to_exact
print(compare_to_exact(result)["max_abs_error"])
```

Every run produces its own directory

```
runs/<run_id>/
    manifest.json        config + package/qiskit versions + seeds + map
    experiments.jsonl    one record per circuit: spec, raw counts, depth, timing
    results.json         reconstructed data table with diagnostics information
    table.txt            formatted table
    validation.json      comparison against Racah's formula
    figures/             run-related figures
```

Analysis is available offline without a simulator via `qlebsch.analysis.load_run(run_dir)`.

## Reproducing the experiments

```bash
python examples/


```


| case | system qubits | QPE ancillas | circuits | max abs. error* | sign accuracy* |
|---|---|---|---|---|---|
| 1/2 $\otimes$ 1/2 | 2 | 1 | 10 | 0.0028 | 100% |
| 1 $\otimes$ 1/2   | 3 | 2 | 16 | 0.0053 | 100% |
| 1 $\otimes$ 1     | 4 | 2 | 27 | 0.0053 | 100% |
| 3/2 $\otimes$ 1   | 5 | 4 | 34 | 0.0077 | 100% |
| 2 $\otimes$ 1/2   | 5 | 4 | 28 | 0.0099 | 100% |

*8192 shots per circuit and 8 Trotter steps, executed on the Aer simulator. See `runs/example_summary.json`.

## Package layout

```
qlebsch/
    spins.py         
    su2.py          
    dicke.py        
    hamiltonian.py   
    qpe.py           
    experiments.py   
    runner.py                
    reconstruct.py   
    pipeline.py     
    analysis.py      
    plots.py        
    validation.py    
```

## Citation

If you use `qlebsch`, please cite this repository. An accompanying paper is currently in preparation.

## License

MIT, copyright Alex J. Martin
