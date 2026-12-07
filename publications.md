# Publications

[← Back to profile](./README.md)

---

## Hidden-in-Plain-Text: A Benchmark for Social-Web Indirect Prompt Injection in RAG

<b>Haoze Guo</b> et al.<br/>
<i>Proceedings of the ACM Web Conference 2026 (WWW '26)</i><br/>
<a href="https://dl.acm.org/doi/abs/10.1145/3774904.3792853"><img src="https://img.shields.io/badge/WWW_2026-21262D?logo=acm&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="WWW 2026" /></a> <a href="https://dl.acm.org/doi/abs/10.1145/3774904.3792853"><img src="https://img.shields.io/badge/DOI-10.1145%2F3774904.3792853-21262D?logo=doi&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="DOI 10.1145/3774904.3792853" /></a>

#### Abstract

Retrieval-augmented generation (RAG) systems increasingly ground responses in user-generated Web content, expanding both usefulness and attack surface. Two web-native threats are especially concerning: indirect prompt injection and retrieval poisoning, where malicious instructions or biased content survive ingestion and influence retrieval or generation. We introduce OpenRAG-Soc, a compact, reproducible benchmark and harness for evaluating web-facing RAG pipelines under these threats as a discrete data package. The suite pairs a social corpus with interchangeable sparse and dense retrievers and deployable mitigations, including HTML/Markdown sanitization, Unicode normalization, and attribution-gated answering. OpenRAG-Soc standardizes end-to-end evaluation from ingestion to generation and reports attack success at answer time, rank shifts in both sparse and dense retrievers, as well as utility and latency. It targets practitioners who need fast, realistic tests to measure risk and harden RAG deployments.

#### BibTeX

```bibtex
@inproceedings{10.1145/3774904.3792853,
  author    = {Guo, Haoze and Wei, Ziqi},
  title     = {Hidden-in-Plain-Text: A Benchmark for Social-Web Indirect Prompt Injection in RAG},
  booktitle = {Proceedings of the ACM Web Conference 2026},
  series    = {WWW '26},
  year      = {2026},
  pages     = {8337--8340},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  location  = {Dubai, United Arab Emirates},
  doi       = {10.1145/3774904.3792853},
  url       = {https://doi.org/10.1145/3774904.3792853}
}
```

---

## ConsentDiff at Scale: Longitudinal Audits of Web Privacy Policy Changes and UI Frictions

<b>Haoze Guo</b><br/>
<i>Extended Abstracts of the CHI Conference on Human Factors in Computing Systems (CHI EA '26)</i><br/>
<a href="https://dl.acm.org/doi/full/10.1145/3772363.3798570"><img src="https://img.shields.io/badge/CHI_EA_2026-21262D?logo=acm&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="CHI EA 2026" /></a> <a href="https://dl.acm.org/doi/full/10.1145/3772363.3798570"><img src="https://img.shields.io/badge/DOI-10.1145%2F3772363.3798570-21262D?logo=doi&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="DOI 10.1145/3772363.3798570" /></a>

#### Abstract

Web privacy is experienced via two public artifacts: site utterances in policy texts, and the actions users are required to take during consent interfaces. In the extensive cross-section audits we’ve studied, there is a lack of longitudinal data detailing how these artifacts are changing together, and if interfaces are actually doing what they promise in policy. ConsentDiff provides that longitudinal view. We build a reproducible pipeline that snapshots sites every month, semantically aligns policy clauses to track clause-level churn, and classifies consent-UI patterns by pulling together DOM signals with cues provided by screenshots. We operationalize claim–UI alignment by mapping policy claims to observable UI predicates, connecting common policy claims to observable predicates, and enabling comparisons over time, regions, and verticals. Our measurements suggest continued policy churn, systematic changes to eliminate a higher-friction banner design, and significantly higher alignment where rejecting is visible and lower friction.

#### BibTeX

```bibtex
@inproceedings{10.1145/3772363.3798570,
  author    = {Guo, Haoze},
  title     = {ConsentDiff at Scale: Longitudinal Audits of Web Privacy Policy Changes and UI Frictions},
  booktitle = {Proceedings of the Extended Abstracts of the 2026 CHI Conference on Human Factors in Computing Systems},
  series    = {CHI EA '26},
  year      = {2026},
  articleno = {185},
  numpages  = {5},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  location  = {Barcelona, Spain},
  doi       = {10.1145/3772363.3798570},
  url       = {https://doi.org/10.1145/3772363.3798570}
}
```

---

## VIRT-LAB: An AI-Powered System for Flexible, Customizable, and Large-scale Team Simulations

Mohammed Almutairi, Charles Chiang, <b>Haoze Guo</b>, et al.<br/>
<i>Adjunct Proceedings of the 38th ACM Symposium on User Interface Software and Technology (UIST Adjunct '25)</i><br/>
<a href="https://dl.acm.org/doi/full/10.1145/3746058.3758994"><img src="https://img.shields.io/badge/UIST_2025-21262D?logo=acm&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="UIST 2025" /></a> <a href="https://dl.acm.org/doi/full/10.1145/3746058.3758994"><img src="https://img.shields.io/badge/DOI-10.1145%2F3746058.3758994-21262D?logo=doi&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="DOI 10.1145/3746058.3758994" /></a>

#### Abstract

Simulating how team members collaborate within complex environments using Agentic AI is a promising approach to explore hypotheses grounded in social science theories and study team behaviors. We introduce VirT-Lab, a user-friendly, customizable, multi-agent, and scalable team simulation system that enables testing teams with LLM-based agents in spatial and temporal settings. This system addresses the current frameworks’ design and technical limitations that do not consider flexible simulation scenarios and spatial settings. VirT-Lab contains a simulation engine and a web interface that enables both technical and non-technical users to formulate, run, and analyze team simulations without programming. We demonstrate the system’s utility by comparing ground truth data with simulated scenarios.

#### BibTeX

```bibtex
@inproceedings{10.1145/3746058.3758994,
  author    = {Almutairi, Mohammed and Chiang, Charles and Guo, Haoze and Belcher, Matthew and Banerjee, Nandini and Milkowski, Maria and Volkova, Svitlana and Nguyen, Daniel and Weninger, Tim and Yankoski, Michael G and Ford, Trenton W and G{\'o}mez-Zar{\'a}, Diego},
  title     = {VIRT-LAB: An AI-Powered System for Flexible, Customizable, and Large-scale Team Simulations},
  booktitle = {Adjunct Proceedings of the 38th Annual ACM Symposium on User Interface Software and Technology},
  series    = {UIST Adjunct '25},
  year      = {2025},
  articleno = {59},
  numpages  = {6},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  location  = {Busan, Republic of Korea},
  doi       = {10.1145/3746058.3758994},
  url       = {https://doi.org/10.1145/3746058.3758994}
}
```
