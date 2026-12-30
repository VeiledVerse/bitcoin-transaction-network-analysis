# Guilty by Association: Finding Illicit Transactions in the Bitcoin Network

This project looks for illicit Bitcoin transactions by the company they keep. I took 203,769 transactions and the payments between them. Around an illicit one, 54% of the known neighbours are illicit too. Around a legal one, it's 2.4%.

![Two groups of transactions. Left, a star: 32 of its 35 labelled transactions are illicit. Right, a line of 183 transactions, all illicit, with 16 licit ones beside it.](figures/illicit-communities.png)

Then I trained models on the past and tested them on the future. A random forest caught 72% of the known illicit transactions. Of the alarms that could be checked, 9 in 10 were right. Graph neural networks, built to use the payments, did worse. After a dark market closed, the forest caught only 3 of 169.

The [notebook](code/elliptic_bitcoin_network_analysis.ipynb) has the whole analysis. To run it, put the Elliptic Data Set from Kaggle in `data/elliptic_bitcoin_dataset/` and install `requirements.txt` with Python 3.14.
