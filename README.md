# Mapping Historical Scientific Knowledge: A Network Analysis of the Emilio Segrè Visual Archives

**Author:** Rebekah Song

**Supported by and in collaboration with:** The American Institute of Physics & the Lab for Computing Cultural Heritage

**View full interactive report:**
<a href="https://rebxkahhs.github.io/esva-network-analysis/index.html">
   through this GitHub webpage
</a>


**View Notebook:** [`ESVA_Network_Analysis.ipynb`](ESVA_Network_Analysis.ipynb)

## Summary
How are scientific subjects connected across historical archival records, and what can these connections reveal about the organization and representation of scientific knowledge?

This project clarifies this question by looking more deeply into how subjects are connected across archival records in the Emilio Segrè Visual Archives (ESVA), maintained by the AIP Niels Bohr Library & Archives. Using archival metadata, I constructed a bipartite network connecting archival records to the subject topics assigned to them: one node type is an archival record, the other is a subject topic, and an edge means a record is tagged with a topic in the metadata. This is a metadata association network. It reflects cataloguing choices, not historical collaboration.

The analysis examines how subject topics are distributed across the archive, which topics appear most frequently, and how the network's structure changes when generic visual descriptors are excluded. Rather than representing historical collaboration or direct relationships between scientists, this network captures the archive's metadata structure and provides a way to examine how historical scientific materials are categorized and indexed.

## Data

[ESVA_Metadata_20261201.csv](ESVA_Metadata_20261201.csv) is made up of 29,802 rows × 21 columns. After dropping 1,942 exact-copy rows and merging one repeated ID, there are **27,859 unique records**. `Subject Topic` is blank for only 78 of them and holds comma-separated topics (428 distinct). 

## Key results (further compute details are in the notebook)
| Measure | Full vocabulary | Content topics |
|---|---|---|
| Record nodes | 27,859 | 27,859 |
| Topic nodes | 428 | 398 |
| Edges | 96,889 | 27,773 |
| Density | 0.81% | 0.25% |
| Connected components | 97 | 12,817 |
| Largest component | 28,157 nodes (99.5%) | 15,387 nodes (54.5%) |
| Isolated nodes | 78 | 12,788 |

*30 generic visual descriptors (e.g., Portraits, Full-face, Eyeglasses) were removed from further exploratory data analysis based on mutual HDSSI 26' cohort discussions*

1. **Records are richly tagged:** 92.7% have 2+ topics (most common: 3).
2. **A few generic terms hold the network together:** `Portraits` is on about 82% of records, and the 30 generic terms account for about 71% of all record-topic links. This creates one giant component (99.5% of nodes).
3. **Content topics are far more fragmented:** without generic terms, about 46% of records (12,788) have no remaining topic, and the network splits into 12,817 components.
4. **Leading content topics:** Equipment and supplies (3,329 records), Meetings (1,825), Laboratories (1,663), Women in science (1,477), Blackboards (1,137).
5. **Small pockets** form around rare topics (e.g., Air pollution, Rock climbing, PT-symmetry).

   
The notebook also includes visualizations of the network structure and the distribution of frequently occurring content topics as seen below:

[Network sample](network_sample.png)

[Top topics](top_topics_content.png)


---

## VISUAL EXPLORATIONS

The following visualizations illustrate how archival records are connected through subject metadata, how topics are distributed across the collection, and how cataloging choices influence the resulting network structure.

### 01. Archival Record–Topic Network

<p align="center">
  <img src="network_sample.png" alt="Bipartite network connecting sampled archival records with subject topics" width="900">
</p>

*Figure 1. Bipartite network visualization of 150 sampled archival records and 12 frequently occurring content topics. Blue circles represent archival records; orange squares represent subject topics. Connections indicate metadata associations.*

### 02. Network Degree Distributions

<p align="center">
  <img src="degree_distributions.png" alt="Record and topic degree distributions" width="900">
</p>

*Figure 2. Distribution of record-level and topic-level connections. The left panel shows how many subject topics are assigned to each record; the right panel shows how frequently topics appear across archival records.*

### 03. Most Frequent Content Topics

<p align="center">
  <img src="top_topics_content.png" alt="Top 20 content topics after removing generic visual descriptors" width="900">
</p>

*Figure 3. Twenty most frequent content topics after removing 30 generic visual descriptors. Equipment and supplies, Meetings, and Laboratories appear among the most frequently assigned content categories.*

### 04. Full Metadata Vocabulary

<p align="center">
  <img src="top_topics_full.png" alt="Top 20 subject topics in the full ESVA metadata vocabulary" width="900">
</p>

*Figure 4. Comparison of frequently occurring generic visual descriptors and content topics in the ESVA metadata. This visualization illustrates how cataloging vocabulary influences the apparent distribution of subject representation.*

---

## Limitations and Interpretation

This analysis describes relationships encoded in archival metadata rather than independently verified historical relationships. An edge indicates that a subject topic was assigned to a record during cataloging; it does not establish collaboration, intellectual influence, or a direct historical connection.

Several methodological limitations can also be considered:

1. **Removal of 30 generic visual descriptors** was a choice based on subjective HDSSI 26' cohort discussions limited to four analysts, so alternative conversations about how to navigate filtering decisions could produce different network structures.
2. **Semantically similar labels** (e.g., Family and Families) are not consolidated, which may fragment topic representation and affect connectivity measures.
3. **Uneven metadata coverage:** Some records have no subject topics remaining after generic descriptors are removed. Since this network relies on the consistency of existing archival metadata, missing or inconsistent subject classifications will influence the observed patterns. Therefore, it is important to consider that network patterns reflect cataloging practices rather than the absence of meaningful content.
4. **Archival representation:** Topic frequency reflects how materials are described and indexed, not to represent every relationship of the historical distribution of scientific activity in the archive.


These limitations are important when interpreting network structure as evidence about historical scientific knowledge. Additional details can be seen in section 4.6 of the notebook.

## Conclusion and Future Directions

This network analysis shows patterns in the organization of historical archival metadata. We can see that even though the full vocabulary network is highly connected, removing generic visual descriptors exposes a much more fragmented structure. This comparison highlights how recurring cataloging terms influence the **apparent relationships** between archival records and how metadata labeling decisions shape the structure researchers encounter when conducting exploratory data analysis on archival collections.

Future work building upon this network analysis will look into how subject classifications vary across time periods, demographics collections, and represented scientific communities. The findings also act as a foundation for broader research into archival data quality and the use of multimodal AI to identify, connect, and interpret historical records. Understanding how metadata structures influence discoverability is important when evaluating whether AI systems can reliably recover underrepresented people and contributions from historical archives.

## Reproducibility
```bash
pip install -r requirements.txt
jupyter notebook ESVA_Network_Analysis.ipynb   # Kernel > Restart & Run All
```
