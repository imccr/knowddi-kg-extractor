# KnowDDI Subgraph Extractor (CPU-only)

Builds the subgraph cache for KnowDDI training. Pure graph preprocessing —
**no PyTorch, no DGL, no GPU required.**
 
## Run

    pip install numpy scipy lmdb networkx tqdm
    python extract_only.py --hop 2 --max_nodes_per_hop 50

Output cache: `data/drugbank/digraph_hop_2_BKG_file/`

## Notes
- `--hop 2` matches the KnowDDI paper.
- `--max_nodes_per_hop` caps neighbours sampled per hop (lower = faster).
  It does **not** drop interactions.
- `--max_links` defaults to 250000, which keeps **all** interactions
  (train 135,023 / valid 19,279 / test 38,528).

## Long runs (laptop can be closed)

    tmux new -s extract
    python -u extract_only.py --hop 2 --max_nodes_per_hop 50 2>&1 | tee extract.log
    # Ctrl+b then d to detach

## After extraction

    zip -r subgraph_cache.zip data/drugbank/digraph_hop_2_BKG_file
