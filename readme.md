# Bitcoin transaction network analysis

Does a transaction's place in the flow of funds say whether it's illicit, and can a graph neural network use that? A network-science study of the Elliptic dataset: 203,769 Bitcoin transactions, 234,355 payment edges, about 2% labelled illicit.

## Findings

- **Alone, illicit transactions look ordinary.** Their degree and centrality are slightly *lower* than licit ones.
- **In groups, they stand out.** Louvain finds 315 communities, some up to ~98% illicit: about 10 times the base rate.
- **The graph is a poor fit for message passing.** Density 5.6e-6, 49 disconnected components (one per time step), no cycles, mean degree 1.15.
- **So the graph model loses.** A 2-layer GCN reaches F1 0.46; a random forest on the node features alone reaches 0.81 on the same split. This reproduces the ordering Weber et al. (2019) report.

## What's here

`code/elliptic_bitcoin_network_analysis.ipynb` holds the whole analysis, with its outputs saved.

## Run it

1. Download the [Elliptic Data Set](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set) from Kaggle (free account needed) and unzip it into `data/`, so the three CSVs end up in `data/elliptic_bitcoin_dataset/`. It's about 700 MB, and git ignores it.
2. Python 3.14 (torch-geometric 2.8.1 doesn't work on 3.15 yet):

   ```
   python -m venv .venv
   .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Open the notebook in Jupyter or VS Code and run all cells. It takes about 4 minutes on a CPU.

networkx stays at 3.6.1 on purpose: 3.7 changed Louvain, and the seeded run no longer finds the 315 communities described here.
