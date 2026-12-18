# Concept growth and connectivity in a literature graph of nonequilibrium quantum matter

## Abstract

The reasoning trajectory one follows when tackling a scientific problem can depend significantly on the knowledge and tools it starts with. Thus, a different intiial condition can lead to a less efficient,wrong or no solution. A supervisor can help a student by pointing out a relevant idea, how it connects to the problem, and where to read more. We wanted to build a knowledge graph that could offer that kind of starting point. Sun et al.’s Think-on-Graph study illustrates the motivation. Giving an LLM a way to search an external knowledge graph improved question-answering accuracy on their benchmarks. [Related work](#related-work)

Since we do not have the AI tools with the capacity of handling a very large number papers in the field of nonequilibrium quantum matter, we chose 66 reviews, lectures, colloquia and tutorials to cover a broad area of this field. We asked an LLM to work through the 3,678 pages, record the concepts it found, and specify how they were related and where those links were supported. The point is that we did not interfere with the way to define concepts and their interaconnecitons, but let te LLM decide about these based on the scientific literature. This produced a graph with 1,544 concepts and 1,731 typed relationships along with 1,754 mathematical expressions and 758 historical concepts. The graph does not cover only theoretical physical concepts but also mathematical equations and historical events (eg. Jarzynski (1997), Crooks(1998-2000)--Boltzmann entropy-- $S_B=k_B ln \Omega$). The paper analysis and graph construction took about 4 hours and 24 minutes across 38 active task turns. [Graph construction](#graph-construction).

Once the graph was built, we looked at how its structure changed over the coverage of the 66 sources. The LLM was asked to  group the  concepts by broad topic, research question, physical setting or theoretical approach. Each concept belonged to only  one subject at a time in each classification [Subject classifications](#sec-partitions)
The main  focus is on the growth of the number of concepts in each  subject as the LLM is covering through the literature. The expectred behaviour is that at some point the growth is inhibited because the more conepts it learns the more frequently they apper in the new literature it covers. This is when the LLM it reaches  the expert level part of the learining curve. Unfortunately, as shown below the number of sources covered doesnt seem to be  enough to make the LLM reach the expert level (at least in the cumulative number of concepts from all subjects and not for a specific choice).


In one late part of the list, that count grew roughly as the square of the cumulative page count. Over the whole sequence, a model with a slower early rate and a faster late rate made smaller errors on portions of the curve held back from fitting. These results show how the graph is organized and how its coverage grew. Whether it helps an LLM answer physics questions more accurately, or changes the route it takes from different starting concepts, remains to be tested. [Concept growth and model comparison](#concept-growth)

The full knowledge graph is available as [graph.json](graph.json). One can use this one or produce his/her own graph based on the field he/she is working on. The file includes schema notes to help readers and AI agents navigate the records.

For more iformation about the knowledge graphs and their use in LLM look at the References section. 
### Recorded AI working time

Paper analysis and graph construction took approximately **4 hours 24 minutes** over **38 active task turns across five chats**. The audited continuation task used **GPT-6.1 Sol** with **medium reasoning effort**. The timing includes tool use and waits within active turns.

<a id="graph-construction"></a>

## 1. Graph construction

The corpus comprises 66 distinct sources ([P01–P66 in the corpus list](corpus-reviews.md)). For each source, the AI-assisted workflow recorded concepts and relationships, noted where the evidence appeared in the paper, and integrated the records into the graph.

The nodes can be  **concept**, **mathematical expression**, or **historical event** . The LLM defines them based on the literature as follows. A **concept**
is a distinct idea, result, or method given a stable identifier and a short definition, a **mathematical expression**  mathematical relationship, and a **historical event**  is chronological information about scientific discoveries. A **relationship** is a directed link between two nodes and all of them are established based on what the literaure suggests. A link marked **synthesis** records an interpretation made while assembling the graph(it is not directly mentioned in the literature but the LLM deduced this connections based on the context).

| Graph element | What it records | Count | Representation in `graph.json` |
| :--- | :--- | ---: | :--- |
| Sources | Corpus reviews, lectures, colloquia and tutorials | 66 | `P01` — `P` identifies a paper or other corpus source. `01` is its source number. |
| Concept nodes | Concepts with stable IDs, definitions and source locations | 1,544 | `C123` — `C` identifies a concept. `123` is its assigned concept number. |
| Concept relationships | Typed links between concepts, with evidence and qualifications | 1,731 | `C01 → C07` (`constrains`) — stored as `from`, `relation`, and `to` fields. |
| Mathematical records | Equations and other mathematical statements indexed from the sources | 1,754 | `M01` — `M` identifies a mathematical record. `01` is its record number. |
| Mathematics-to-concept links | Connections between mathematical records and the concepts they describe | 3,053 | `M01 → C09` (`defines`) — the mathematical record points to the concept. |
| Historical records | Source-indexed historical relations | 758 | `H01` — `H` identifies a historical record. `01` is its record number. |
| History-to-concept links | Connections between historical records and relevant concepts | 1,515 | `H01 → C03` (`historical-context-for`) — the historical record points to the concept. |

A concept keeps the same ID across all four subject classifications. Its source papers are recorded separately.

Of the 1,731 concept relationships, 235 are marked as synthesis. Distinct relationship records between the same endpoints count separately. The connectivity and growth analyses use the concept relationships.


### Example: The Tasaki–Crooks work relation

The Tasaki–Crooks relation connects the work measured in a forward experiment
to the work measured in a separately prepared reverse experiment.

```mermaid
flowchart LR
    M["Mathematical expression · M1553<br/>Forward and reverse work probability ratio"]
    H["Historical record · H637<br/>Jarzynski's 1997 equality and Crooks's 1999 relation"]
    C["Concept · C1375<br/>Tasaki–Crooks work relation"]
    S["Concept · C1407<br/>Work fluctuation relations and memory dynamics"]

    M -->|expresses| C
    H -->|provides historical context for| C
    S -. connects to · synthesis .-> C
```

**Mathematical expression (M1553).** If $P_F(W)$ is the probability
density for work $W$ in the forward experiment and $P_R(-W)$ is the
probability density for work $-W$ in the reverse experiment, then

$$
\frac{P_F(W)}{P_R(-W)} = e^{\beta(W-\Delta F)}.
$$

Here $\Delta F$ is the equilibrium free-energy difference and
$\beta=1/(k_{\mathrm B}T)$. [Review P61, §II.C](https://arxiv.org/abs/1012.2268v5)

**Historical record (H637).** The review places Jarzynski’s 1997 work
equality and Crooks’s 1999 relation in the development of fluctuation
theorems. [Review P61, §§I and II.C](https://arxiv.org/abs/1012.2268v5)

**Synthesis link (C1407 → C1375).** The graph connects the broader result
that canonical work fluctuation relations hold independently of memory
in the reduced dynamics to the specific forward–reverse work relation.
This link was added while assembling the graph. [Review P62, §IV.B](https://arxiv.org/abs/1911.11660v4)

<a id="sec-partitions"></a>

## 2. Subject classifications

A **classification** groups the same 1,544 concepts by criterion. Here are the following four classifications, each with a different organizing criterion. The table below summarizes the number of subjects in each classification and the number of crossing relationships between subjects.

| Classification | Organizing principle | Subjects | Crossing relationships |
| :--- | :--- | ---: | ---: |
| [Broad topic](#original-subjects) | Broad topics in the review corpus | 6 | 170 (9.8%) |
| [Research question](#research-question-classification) | What the source investigates | 4 | 176 (10.2%) |
| [Physical setting](#physical-setting-classification) | What system or protocol the source studies | 5 | 239 (13.8%) |
| [Theoretical approach](#theoretical-approach-classification) | What methods or formalism the source uses | 4 | 157 (9.1%) |


<a id="original-subjects"></a>

### 2.1. Broad topic

This classification groups concepts by the broad topic of the corpus that this concept belong to.

<a id="net"></a>

![Figure 1](Figures/network-light.png)

**Figure 1.** Broad topic network. Color and clustering show subject assignments. Each line depicts a relationship record, with possible overlap.

| Subject | Concepts | Internal | Crossing incident |
| :--- | ---: | ---: | ---: |
| Circuits, information & methods | 248 | 242 | 87 |
| Transport, CFT & fluctuations | 491 | 539 | 71 |
| Open systems, memory & driving | 454 | 438 | 90 |
| Mpemba & symmetry | 24 | 31 | 18 |
| Localization, scars & Floquet | 298 | 277 | 58 |
| Fractons & constraints | 29 | 34 | 16 |

Each crossing counts once in the graph total and once for each endpoint subject in the table.

<a id="research-question-classification"></a>

### 2.2. Research question

This classification groups concepts by the main question that the scientific publications address. Transport and fluctuations is the largest group, while information and state characterization has the largest share of its incident relationships crossing to other subjects (28.3%).

| Subject | Concepts |
| :--- | ---: |
| Information and state characterization | 175 |
| Transport and fluctuations | 491 |
| Relaxation and memory | 420 |
| Phases, constraints and driven matter | 458 |

![Research question network](Figures/partition-0.png)

**Figure 2(a).** Network clustered by research question.

<a id="physical-setting-classification"></a>

### 2.3. Physical setting

This classification groups concepts by the setting documented in their sources. 63 of them were left  unassigned due to insufficient evidence from the corpus.

| Subject | Concepts |
| :--- | ---: |
| Circuit and measurement protocols | 81 |
| Open and reservoir-coupled systems | 693 |
| Isolated and coherently driven matter | 657 |
| Frameworks spanning settings | 50 |
| Setting unassigned | 63 |

![Physical setting network](Figures/partition-1.png)

**Figure 2(b).** Network clustered by physical setting.

<a id="theoretical-approach-classification"></a>

### 2.4. Theoretical approach

This classification groups concepts by the principal methods in their sources. Reduced dynamics and response contains the most concepts. Quantum information and state representations has the highest share of incident relationships crossing to other subjects (25.0%).

| Subject | Concepts |
| :--- | ---: |
| Quantum information and state representations | 252 |
| Reduced dynamics and response | 520 |
| Continuum and statistical theories | 444 |
| Spectra, symmetries and constraints | 328 |

![Theoretical approach network](Figures/partition-2.png)

**Figure 2(c).** Network clustered by theoretical approach.

<a id="concept-growth"></a>

## 3. Concept growth and model comparison

**Cumulative number of concepts** is the number of distinct concepts recorded by a given point in the corpus. After the first $k$ papers, the coverage $C_k$ counts each concept once, at its earliest cited paper. A relationship enters when both concepts and all of its cited papers are present. We plot coverage against both the number of papers $k$ and their cumulative full-PDF page count $p_k$. The two axes show how the same coverage grows by source and by volume of material.

Figure 3 shows growth by broad topic. Appendix [A](#app-partition-analysis) shows how the same analysis looks under the three other classifications. Appendix [B](#app-subject-power) gives the fitted growth curves for each subject.


<a id="growth"></a>

![Figure 3](Figures/groups.png)

**Figure 3.** Cumulative concepts and internal relationships by broad topic, followed by all relationships per covered concept. The final ratio is $1731/1544=1.12$.

We use a **power law** to summarize how coverage changes with page count. In $C(p)=A(p/3000)^\alpha$, the exponent $\alpha$ describes how quickly coverage grows. An exponent near 2 means the fitted curve is nearly quadratic over that window. The full range gives $\alpha=1.188$. The late window $p\geq2500$ gives $\alpha=1.983$ ($R^2_{\log}=0.988$, 24 endpoints). Cutoffs at 2000, 2800 and 3200 pages give 2.136, 1.810 and 2.35.

<a id="raw"></a>

![Figure 4](Figures/endpoints.png)

**Figure 4.** Cumulative concept counts at paper endpoints and fitted power laws.

To fit a power law, we fit a straight line to the logarithms of the positive counts and the corresponding paper or page counts, giving each paper endpoint equal weight. On the subject plots in Appendix [B](#app-subject-power), dots show the observed counts, dashed lines show fits over the full sequence, and solid red lines show fits to the late window. A flat curve has an exponent of zero. Comparing the full and late fits shows how much the result depends on where a subject’s papers appear in the reading sequence.

For the full sequence, we interpolate between endpoints and the origin, then apply a centered 200-page average clipped at the boundaries. A continuous broken line fitted by least squares in concept counts on a uniform page grid gives about 18 concepts per 100 pages before its fitted break near page 1,952 and 65 thereafter. The break lies between two observed paper endpoints. To compare models, we withheld six contiguous page blocks in turn, excluded training points within 100 pages of each test block, and measured the errors on the withheld points. Root mean square errors were 19.5 concepts for the broken line, 53.4 for a power law, 58.3 for a quadratic and 226.5 for a straight line. The power fit on the smoothed full sequence gives $\alpha=1.947$. The held-out errors favor the two-rate description for this reading order.

Figure 5 shows three curves fitted to the same centered 200-page moving average (black line). The gray dots mark the observed concept counts at paper endpoints.

- **Two-segment line (blue dashed).** With $p$ the cumulative page count, the fitted concept count is

  $$
  \widehat C(p)=
  \begin{cases}
  1.05+0.17844p, & p\leq 1951.59,\\
  -916.27536+0.64848p, & p>1951.59.
  \end{cases}
  $$
- **Power law (orange dotted).** A single exponent, $\alpha=1.947$, describes how coverage scales with page count over the full sequence.
- **Quadratic (green dash-dotted).** A second-degree polynomial lets the rate of accumulation change smoothly with page count.

<a id="smooth"></a>

![Figure 5](Figures/smoothed.png)

**Figure 5.** Cumulative concept coverage at paper endpoints, its centered 200-page moving average, and fitted curves.

<a id="related-work"></a>

## References

<a id="besta2024got"></a>

**Besta et al.**. M. Besta et al., Graph of Thoughts: Solving Elaborate Problems with Large Language Models. AAAI (2024). [doi:10.1609/aaai.v38i16.29720](https://doi.org/10.1609/aaai.v38i16.29720).

<a id="sun2024tog"></a>

**Sun et al.**. J. Sun et al., Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph. ICLR (2024). [arXiv:2307.07697](https://arxiv.org/abs/2307.07697).

<a id="iacopini2018"></a>

**Iacopini et al.**. I. Iacopini, S. Milojević, and V. Latora, Network Dynamics of Innovation Processes. Phys. Rev. Lett. **120**, 048301 (2018). [doi:10.1103/PhysRevLett.120.048301](https://doi.org/10.1103/PhysRevLett.120.048301).

<a id="dibona2025"></a>

**Di Bona et al.**. G. Di Bona, A. Bellina, G. De Marzo, A. Petralia, I. Iacopini, and V. Latora, The dynamics of higher-order novelties. Nat. Commun. **16**, 393 (2025). [doi:10.1038/s41467-024-55115-y](https://doi.org/10.1038/s41467-024-55115-y).

<a id="krenn2020"></a>

**Krenn and Zeilinger**. M. Krenn and A. Zeilinger, Predicting research trends with semantic and neural networks with an application in quantum physics. Proc. Natl. Acad. Sci. USA **117**, 1910–1916 (2020). [doi:10.1073/pnas.1914370116](https://doi.org/10.1073/pnas.1914370116).

<a id="tomczak2026"></a>

**Tomczak et al.**. M. Tomczak et al., Forecasting Research Trends Using Knowledge Graphs and Large Language Models. Adv. Intell. Syst. **8**, 2401124 (2026). [doi:10.1002/aisy.202401124](https://doi.org/10.1002/aisy.202401124).

<a id="app-partition-analysis"></a>

## Appendix A. Connectivity and growth by classification

Figures 6–8 repeat the [Figure 3 analysis](#growth) for the three alternative classifications. The panels show how many concepts accumulate, how many relationships stay within a subject, and how many such relationships there are per concept. The colors match the network maps in Section [2](#sec-partitions).

In the tables, **crossing share** is the number of links from a subject to other subjects divided by all links involving that subject. A link between two subjects appears in both of their rows. Changing the classification changes the boundaries between subjects, while the graph-wide totals stay the same.

### Research question

| Subject | Within subject | To other subjects | Crossing share |
| :--- | ---: | ---: | ---: |
| Information and state characterization | 185 | 73 | 28.3% |
| Transport and fluctuations | 539 | 71 | 11.6% |
| Relaxation and memory | 398 | 113 | 22.1% |
| Phases, constraints and driven matter | 433 | 95 | 18.0% |

<a id="partition-growth-0"></a>

![Figure 6](Figures/partition-analysis-0.png)

**Figure 6.** Growth by research question.

### Physical setting

| Subject | Within subject | To other subjects | Crossing share |
| :--- | ---: | ---: | ---: |
| Circuit and measurement protocols | 90 | 74 | 45.1% |
| Open and reservoir-coupled systems | 685 | 125 | 15.4% |
| Isolated and coherently driven matter | 645 | 126 | 16.3% |
| Frameworks spanning settings | 33 | 107 | 76.4% |
| Setting unassigned | 39 | 46 | 54.1% |

<a id="partition-growth-1"></a>

![Figure 7](Figures/partition-analysis-1.png)

**Figure 7.** Growth by physical setting.

Frameworks spanning settings have the highest crossing share of any subject in these three classifications.

### Theoretical approach

| Subject | Within subject | To other subjects | Crossing share |
| :--- | ---: | ---: | ---: |
| Quantum information and state representations | 261 | 87 | 25.0% |
| Reduced dynamics and response | 504 | 101 | 16.7% |
| Continuum and statistical theories | 489 | 68 | 12.2% |
| Spectra, symmetries and constraints | 320 | 58 | 15.3% |

<a id="partition-growth-2"></a>

![Figure 8](Figures/partition-analysis-2.png)

**Figure 8.** Growth by theoretical approach.

<a id="app-subject-power"></a>

## Appendix B. Subject-level power fits

The tables give the fitted amplitude $A$ and exponent $\alpha$ for each subject. Paper-based fits use $k/66$ and page-based fits use $p/3000$. The full fits use all endpoints with positive subject counts. The late fits use the same 24 endpoints (P43–P66) on both axes. The [fit data](subject-power-laws.csv) include the exact endpoints and log-space $R^2$ values.

### Broad topic (Figure 1)

| Subject | Papers, full $A$ | Papers, full $\alpha$ | Papers, late $A$ | Papers, late $\alpha$ | Pages, full $A$ | Pages, full $\alpha$ | Pages, late $A$ | Pages, late $\alpha$ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Circuits, information & methods | 145.4 | 0.591 | 214.6 | 1.923 | 129.3 | 0.550 | 132.9 | 2.000 |
| Transport, CFT & fluctuations | 383.1 | 1.938 | 578.8 | 2.419 | 256.6 | 1.782 | 315.7 | 2.579 |
| Open systems, memory & driving | 550.7 | 2.226 | 454.4 | 0.570 | 306.4 | 1.786 | 394.3 | 0.592 |
| Mpemba & symmetry | 25.5 | 0.153 | 24.0 | 0.000 | 24.7 | 0.139 | 24.0 | 0.000 |
| Localization, scars & Floquet | 173.6 | 2.131 | 394.1 | 6.253 | 100.6 | 1.792 | 81.0 | 6.975 |
| Fractons & constraints | 30.1 | 0.119 | 29.0 | 0.000 | 29.4 | 0.113 | 29.0 | 0.000 |

<a id="subject-power-laws-0"></a>

![Figure 9](Figures/subject-power-laws-0.png)

**Figure 9.** Broad topic (Figure 1). Each row compares one subject on the same count scale in both panels.

### Research question

| Subject | Papers, full $A$ | Papers, full $\alpha$ | Papers, late $A$ | Papers, late $\alpha$ | Pages, full $A$ | Pages, full $\alpha$ | Pages, late $A$ | Pages, late $\alpha$ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Information and state characterization | 119.4 | 0.498 | 126.0 | 0.602 | 108.2 | 0.464 | 108.9 | 0.549 |
| Transport and fluctuations | 383.1 | 1.938 | 578.8 | 2.419 | 256.6 | 1.782 | 315.7 | 2.579 |
| Relaxation and memory | 384.3 | 2.004 | 479.3 | 2.414 | 239.1 | 1.747 | 260.6 | 2.663 |
| Phases, constraints and driven matter | 546.9 | 2.224 | 443.5 | 1.404 | 315.2 | 1.930 | 312.0 | 1.492 |

<a id="subject-power-laws-1"></a>

![Figure 10](Figures/subject-power-laws-1.png)

**Figure 10.** Research question. Each row compares one subject on the same count scale in both panels.

### Physical setting

| Subject | Papers, full $A$ | Papers, full $\alpha$ | Papers, late $A$ | Papers, late $\alpha$ | Pages, full $A$ | Pages, full $\alpha$ | Pages, late $A$ | Pages, late $\alpha$ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Circuit and measurement protocols | 79.7 | 0.327 | 79.2 | 0.071 | 74.3 | 0.298 | 77.9 | 0.068 |
| Open and reservoir-coupled systems | 773.5 | 2.340 | 704.7 | 0.907 | 415.9 | 1.869 | 562.0 | 0.943 |
| Isolated and coherently driven matter | 530.2 | 1.974 | 775.6 | 3.969 | 352.7 | 1.816 | 285.2 | 4.356 |
| Frameworks spanning settings | 53.2 | 1.742 | 52.9 | 1.863 | 34.2 | 1.442 | 33.2 | 1.929 |
| Setting unassigned | 55.3 | 2.104 | 48.7 | 1.480 | 33.3 | 1.946 | 33.8 | 1.482 |

<a id="subject-power-laws-2"></a>

![Figure 11](Figures/subject-power-laws-2.png)

**Figure 11.** Physical setting. Each row compares one subject on the same count scale in both panels.

### Theoretical approach

| Subject | Papers, full $A$ | Papers, full $\alpha$ | Papers, late $A$ | Papers, late $\alpha$ | Pages, full $A$ | Pages, full $\alpha$ | Pages, late $A$ | Pages, late $\alpha$ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Quantum information and state representations | 175.4 | 0.681 | 215.1 | 0.913 | 153.7 | 0.637 | 171.4 | 0.941 |
| Reduced dynamics and response | 584.3 | 2.009 | 511.1 | 0.943 | 344.6 | 1.614 | 404.2 | 0.969 |
| Continuum and statistical theories | 340.1 | 1.891 | 544.4 | 2.519 | 229.6 | 1.737 | 289.4 | 2.700 |
| Spectra, symmetries and constraints | 237.3 | 2.271 | 393.9 | 4.745 | 147.2 | 2.058 | 118.7 | 5.279 |

<a id="subject-power-laws-3"></a>

![Figure 12](Figures/subject-power-laws-3.png)

**Figure 12.** Theoretical approach. Each row compares one subject on the same count scale in both panels.

<a id="app-prior-scaling"></a>

<!-- ## Appendix C. Scaling results in prior studies

### Iacopini, Milojević and Latora (2018).

Using concepts extracted from abstracts in publication order, the authors fitted $S(t)\propto t^\beta$, with $S$ counting distinct concepts and $t$ counting all concept occurrences. They obtained $\beta=0.82$ in astronomy, 0.85 in ecology, 0.91 in economics and 0.87 in mathematics. They calibrated a reinforced random walk on concept co-occurrences to reproduce these exponents ([Iacopini et al.](#iacopini2018), Fig. 3 and Table I).

### Di Bona et al. (2025).

Using lemmatized title words from 19,000 journal sequences, the authors counted distinct words and ordered word pairs and triplets. Log–log fits over the last 100 logarithmically sampled checkpoints gave exponents of 0.64 for words and 0.88 for pairs on the averaged Semantic Scholar curves. Here the progression variable counts word or tuple occurrences ([Di Bona et al.](#dibona2025), Fig. 1c and Methods).

### Krenn and Zeilinger (2020).

SemNet links concepts co-occurring in the titles or abstracts of roughly 750,000 physics papers. The authors tracked annual concept and pair counts and used historical snapshots to predict future links. Figure 3 tracks selected concepts and pairs. The study reports no exponent for cumulative distinct-concept coverage ([Krenn and Zeilinger](#krenn2020), Secs. II–III and Fig. 3).

### Tomczak et al. (2026).

The authors used GPT-3.5, Llama 2 and Mixtral to extract graphs from full-text chunks of *Journal of Nuclear Materials* papers. Their discrete maximum-likelihood fit of $P(k)\propto k^{-\gamma}$ describes the out-degree distribution. They report power-law behavior for GPT-3.5 and find that both Mixtral variants match aspects of its graph more closely than Llama 2. Their temporal analysis separately fits exponential decay of shortest-path lengths ([Tomczak et al.](#tomczak2026), Secs. 2.1–2.2, 3.1 and 3.4).

The paper gives no numerical $\gamma$. Digitizing their Fig. 4(b) and dividing counts by bin widths gives $\gamma\approx3.2$ for GPT and $\gamma\approx2.0$ for GPT All data over bins spanning roughly $k=19$–560. One GPT bin was obscured. Fits to visible rank-curve segments in Fig. 4(a) give approximately 3.0 and 2.1, respectively. These image-based estimates depend on the fit window.

In our graph, counting distinct outgoing neighbors and using discrete maximum likelihood for $k\geq2$ gives $\gamma=4.62$ for 378 nodes with observed degrees 2–6. This narrow range limits comparison with the much broader degree range in Tomczak et al. The degree exponent describes connectivity within a graph, whereas the exponents in Appendix [B](#app-subject-power) describe concept accumulation as papers or pages are included. -->
