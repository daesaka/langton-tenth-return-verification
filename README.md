# The ninth and tenth returns of Langton's ant
## Reproducibility supplement (review revision, 2026-12-28)

The two archives in this repository form a self-contained verification package. It accompanies the manuscript, which claims the
first ten positive origin returns for every integer q >= 6, starting all white
on the regular infinite square tiling {4,q}. It is a computer-assisted theorem;
the finite selected-q traces and fitted maps are NOT assumptions of the proof.
The manuscript is prepared separately for Hexagon.

### Extract both archives

Download both ZIP files and extract them into the same directory.

```sh
unzip verification-part1-core.zip
unzip verification-part2-root-replay.zip
sha256sum -c SHA256SUMS
```

Part 1 contains J2 and J3; part 2 contains J4 and J5. Both are required.
The paper source and PDF are separate.

### Requirements

Linux (or a compatible environment), Python 3, numpy, sympy, a C++17 compiler,
the Z3 shared library (libz3.so.4; on Debian/Ubuntu install libz3-4), and
scikit-learn only for optional map fitting. The ctypes wrapper is in J2/z3_lia.py.
Run all commands from the extracted archive root with Python assertions enabled (do not use python -O). A multiple-core machine and
at least 4 GB RAM are recommended for the verifier (8 GB for the optional trace
generation). For a slower machine, reduce the worker count arguments. Timing
depends on hardware; the complete checks can take many minutes. The final proof
does not depend on the machine-generated training trajectories.

### Fast audit and full replay

1. Verify checksums before modifying anything:
   `sha256sum -c SHA256SUMS`
2. Audit the recorded proof and the correspondence of all 218,542 hierarchical
   root cases to their normalized keys and exact solver inputs:
   `python J5/audit.py --rekey`
   This regenerates the case-to-key correspondence, checks all 350,142 input
   parts, checks exact leaf/branch/injection/return coverage and reaggregates
   the saved logs. It also checks the exact set of replayed origin scripts, the later marker domains and positivity of the return-time differences for q >= 6. This is an audit of evidence, not a replay of each search.
3. Recompute every local predecessor and injection proof directly:
   `python J5/final_maps_p10.py 8`
   It uses the final witness JSON, not the training input. All expected domains,
   positions, target bounds, time order, colours and target injectivity are
   generated anew. Look for any LOCAL FAILURE / INJECTIVITY FAILURE; then run
   the audit again, which rejects any failure, missing result, or unknown.
4. Recompute early origin predicates (including the initial marker):
   `python J5/early_returns.py`
   Regenerate and compare later SMT proof queries:
   `python J5/check_origin_scripts.py`
   Replay all 3,522 stored origin queries:
   `python J5/replay_origins.py 8`
   Re-run the audit.
5. Recompute the full root separation directly with the unified cancellation
   search:
   `g++ -O3 -std=c++17 J5/reduce_search.cpp -o J5/reduce_search`
   `python J5/test_reduce_search.py`
   `python J5/replay_all_roots.py 8 10000000`
   The last command independently verifies all 350,142 parts, including the
   92,520 from the prior P8 stage. It writes fresh records under J5/fresh_roots.
   UNSAT is a completed exhaustion; LIMIT/POSSIBLE is not proof. Any such result
   causes the replay assertion to fail. A larger node budget can be supplied
   as the second argument if needed. No actual SAT or LIMIT remained in the
   recorded unified replay, even though the P10 extension used a lower
   5-million-node limit; the prior stage used a 10-million-node limit.
   Local and return checks use SMT; root checks are exact integer C++ search.

The recorded verification has the following results:
- 3,517 leaf types; 7,724 branches; 634 roots, 7,090 non-root branches.
- 3,517 coverage obligations, 7,941 within-leaf branch-pair comparisons,
  7,724 order/colour/range checks, 7,090 exact position checks.
- 31,069 target injection checks.
- 218,542 root comparison cases, 175,071 normalized keys, 350,142 parts;
  all verified by the same cancellation search. Maximum cutoff 1516,
  max word length 28, max phase variables 18.
- Origin: 192 early leaf types, 3,325 later types with 3,319 representatives,
  marker-pose and endpoint tests; 3,522 SMT queries replayed UNSAT.
- Random small-domain brute force regression: 1,000 cases, 407 true identities,
  zero false UNSAT. The solver is a sound overapproximation, not a general SAT
  solver. Some feasible or infeasible branches can return POSSIBLE.
- Independently re-keyed all 218,542 comparisons and checked their encodings.

### Files

- `J2/bridge_grammar.py`: exact grammar, length and endpoint identities.
- `J3/events.py`: leaf enumeration and addresses. `reflection.py`: faithful
  group pair representation and deterministic normal form predicate.
- `J3/logic.py`, `prove_maps.py`: integer queries for the predecessor criterion.
- `J5/prev_rules_final_3517.json`: mathematical predecessor witness. Test vector
  order is [q, x0, ..., xd-1, constant]; the true flag means <= 0, the false
  flag means > 0. Target maps use the same affine coefficient convention.
  Target leaf -1 means root. All leaves are zero based.
- `J3/root_proof.py`, `bv_solver.py`: hierarchy-relative keys and phase encoding.
- `J5/cases_3517.csv`, `keys_3517.json`, `input_3517.txt`: exact comparison
  set and extension input; `J4/cases.txt`, `J4/input_1696.txt`: remaining earlier
  input. All three are necessary for the full replay. The numeric ID namespace
  is shared. Input header fields are id, append-c flag, word length, number of
  phase differences, min q, cap, shift-phase, shift-constant. Then each difference
  record sign, B, difference-flag, u, v, same-leaf flag (999 denotes absent
  bound), then each label phase and constant. The extra append is already
  encoded in the word; the flag is part of the output key.
- `J5/solve_initial_*.jsonl` and `solve_old_*.jsonl`: unified solver outputs,
  exactly one completed result for each part. The old prefixes were replayed
  anew by the same reduction solver; there is no reliance on a separate
  companion archive.
- `J3/return_cert/`, `J5/early_cert/`: SMT scripts. Some extra earlier boundary
  checks are archived but the proof uses exactly the 3,522 files selected by
  replay_origins.py.
- `J5/audit_roots.log`, `audit_final.log`, `audit_unified.log`,
  `origin_scripts.log`: completed audits. Other logs preserve provenance.
- `J5/trace_flat.cpp`, `generate_p10.py`: optional finite-q direct replay
  (build with g++ -O3 -std=c++17 J5/trace_flat.cpp -o J5/trace_flat).
  Running generate_p10.py regenerates large temporary binary arrays for q=6..9
  and refuses to proceed if an observed read differs from the grammar. The
  origin list excludes the final endpoint because it is not a read.
- The training/repair scripts and fitted maps show how the certificate was
  discovered. They are not needed for verification.

### Scope and integrity

The proof establishes only this finite prefix for q >= 6; it is not an
infinite-depth theorem, and does not prove an eleventh return or a highway.
The integer checks use Z3 and the exhaustive algorithm uses exact integers.
External referee review / independent replication
by another research group is still outstanding.

### Review revision
The added
J5/review_spot_replay.py script rechecks a deterministic selection of local,
injection, origin and root-search obligations after building J5/reduce_search.
Run it from the archive root with `python J5/review_spot_replay.py`.
The corresponding review logs are included in J5. The original full solver
records are retained; the fresh review sampled solver obligations and checked
the full case/input correspondence.
