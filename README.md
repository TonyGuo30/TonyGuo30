<h1 align="center">Hi 👋, I'm Tony Guo</h1>
<h3 align="center">Major in CompSci & CompEng | HCI & NLP & Privacy Researcher</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1000&color=8B949E&center=true&vCenter=true&width=620&lines=Indirect+prompt+injection+%26+RAG+security;Web+privacy+audits+%26+consent+UX;LLM+agents+for+team+simulation;Building+Cross-Application+CLI" alt="Research focus" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Computer_Science-0D1117?style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="Computer Science" />
  <img src="https://img.shields.io/badge/Computer_Engineering-0D1117?style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="Computer Engineering" />
  <img src="https://img.shields.io/badge/HCI-21262D?style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="HCI" />
  <img src="https://img.shields.io/badge/NLP-21262D?style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="NLP" />
  <img src="https://img.shields.io/badge/Privacy-21262D?style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="Privacy" />
</p>

- 🔭 I’m currently working on **Cross-Application CLI** &nbsp;<img src="https://img.shields.io/badge/status-in_progress-21262D?style=flat-square&labelColor=0D1117" alt="in progress" align="center" />

<h3 align="left">Selected Publications:</h3>

- **Hidden-in-Plain-Text: A Benchmark for Social-Web Indirect Prompt Injection in RAG**<br/>
  <b>Haoze Guo</b> et al.<br/>
  <i>Proceedings of the ACM Web Conference 2026 (WWW '26)</i><br/>
  <a href="https://doi.org/10.1145/3774904.3792853"><img src="https://img.shields.io/badge/WWW_2026-21262D?logo=acm&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="WWW 2026" /></a> <a href="https://doi.org/10.1145/3774904.3792853"><img src="https://img.shields.io/badge/DOI-10.1145%2F3774904.3792853-21262D?logo=doi&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="DOI 10.1145/3774904.3792853" /></a>

  <details>
  <summary>Abstract</summary>

  Retrieval-augmented generation (RAG) systems increasingly ground responses in user-generated Web content, expanding both usefulness and attack surface. Two web-native threats are especially concerning: indirect prompt injection and retrieval poisoning, where malicious instructions or biased content survive ingestion and influence retrieval or generation. We introduce OpenRAG-Soc, a compact, reproducible benchmark and harness for evaluating web-facing RAG pipelines under these threats as a discrete data package. The suite pairs a social corpus with interchangeable sparse and dense retrievers and deployable mitigations, including HTML/Markdown sanitization, Unicode normalization, and attribution-gated answering. OpenRAG-Soc standardizes end-to-end evaluation from ingestion to generation and reports attack success at answer time, rank shifts in both sparse and dense retrievers, as well as utility and latency. It targets practitioners who need fast, realistic tests to measure risk and harden RAG deployments.

  </details>
  <details>
  <summary>BibTeX</summary>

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

  </details>

- **ConsentDiff at Scale: Longitudinal Audits of Web Privacy Policy Changes and UI Frictions**<br/>
  <b>Haoze Guo</b><br/>
  <i>Extended Abstracts of the CHI Conference on Human Factors in Computing Systems (CHI EA '26)</i><br/>
  <a href="https://doi.org/10.1145/3772363.3798570"><img src="https://img.shields.io/badge/CHI_EA_2026-21262D?logo=acm&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="CHI EA 2026" /></a> <a href="https://doi.org/10.1145/3772363.3798570"><img src="https://img.shields.io/badge/DOI-10.1145%2F3772363.3798570-21262D?logo=doi&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="DOI 10.1145/3772363.3798570" /></a>

  <details>
  <summary>Abstract</summary>

  Web privacy is experienced via two public artifacts: site utterances in policy texts, and the actions users are required to take during consent interfaces. In the extensive cross-section audits we’ve studied, there is a lack of longitudinal data detailing how these artifacts are changing together, and if interfaces are actually doing what they promise in policy. ConsentDiff provides that longitudinal view. We build a reproducible pipeline that snapshots sites every month, semantically aligns policy clauses to track clause-level churn, and classifies consent-UI patterns by pulling together DOM signals with cues provided by screenshots. We operationalize claim–UI alignment by mapping policy claims to observable UI predicates, connecting common policy claims to observable predicates, and enabling comparisons over time, regions, and verticals. Our measurements suggest continued policy churn, systematic changes to eliminate a higher-friction banner design, and significantly higher alignment where rejecting is visible and lower friction.

  </details>
  <details>
  <summary>BibTeX</summary>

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

  </details>

- **VIRT-LAB: An AI-Powered System for Flexible, Customizable, and Large-scale Team Simulations**<br/>
  Mohammed Almutairi, Charles Chiang, <b>Haoze Guo</b>, et al.<br/>
  <i>Adjunct Proceedings of the 38th ACM Symposium on User Interface Software and Technology (UIST Adjunct '25)</i><br/>
  <a href="https://doi.org/10.1145/3746058.3758994"><img src="https://img.shields.io/badge/UIST_2025-21262D?logo=acm&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="UIST 2025" /></a> <a href="https://doi.org/10.1145/3746058.3758994"><img src="https://img.shields.io/badge/DOI-10.1145%2F3746058.3758994-21262D?logo=doi&style=flat-square&labelColor=0D1117&color=21262D&logoColor=white" alt="DOI 10.1145/3746058.3758994" /></a>

  <details>
  <summary>Abstract</summary>

  Simulating how team members collaborate within complex environments using Agentic AI is a promising approach to explore hypotheses grounded in social science theories and study team behaviors. We introduce VirT-Lab, a user-friendly, customizable, multi-agent, and scalable team simulation system that enables testing teams with LLM-based agents in spatial and temporal settings. This system addresses the current frameworks’ design and technical limitations that do not consider flexible simulation scenarios and spatial settings. VirT-Lab contains a simulation engine and a web interface that enables both technical and non-technical users to formulate, run, and analyze team simulations without programming. We demonstrate the system’s utility by comparing ground truth data with simulated scenarios.

  </details>
  <details>
  <summary>BibTeX</summary>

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

  </details>

<h3 align="left">Connect with me:</h3>
<p align="left">
  <a href="https://www.linkedin.com/in/tony-guo-76622a281/"><img src="https://img.shields.io/badge/LinkedIn-Tony_Guo-21262D?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDQuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDEgMSAwLTQuMTI1IDIuMDYyIDIuMDYyIDAgMCAxIDAgNC4xMjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D&style=for-the-badge&labelColor=0D1117&color=21262D&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://scholar.google.com/citations?user=aqYhy6cAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google_Scholar-Tony_Guo-21262D?logo=googlescholar&style=for-the-badge&labelColor=0D1117&color=21262D&logoColor=white" alt="Google Scholar" /></a>
  <a href="https://github.com/tonyguo30"><img src="https://img.shields.io/badge/GitHub-tonyguo30-21262D?logo=github&style=for-the-badge&labelColor=0D1117&color=21262D&logoColor=white" alt="GitHub" /></a>
  <a href="https://github.com/tonyguo30?tab=repositories"><img src="https://img.shields.io/github/stars/tonyguo30?label=Total%20Stars&style=for-the-badge&labelColor=0D1117&color=21262D&logoColor=white" alt="Stars" /></a>
</p>

<h3 align="left">Languages and Tools:</h3>
<p align="left"> <a href="https://developer.android.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/android/android-original-wordmark.svg" alt="android" width="40" height="40"/> </a> <a href="https://www.arduino.cc/" target="_blank" rel="noreferrer"> <img src="https://cdn.worldvectorlogo.com/logos/arduino-1.svg" alt="arduino" width="40" height="40"/> </a> <a href="https://aws.amazon.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/amazonwebservices/amazonwebservices-original.svg" alt="aws" width="40" height="40"/> </a> <a href="https://www.gnu.org/software/bash/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/gnu_bash/gnu_bash-icon.svg" alt="bash" width="40" height="40"/> </a> <a href="https://www.docker.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="40" height="40"/> </a> <a href="https://www.figma.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/figma/figma-icon.svg" alt="figma" width="40" height="40"/> </a> <a href="https://firebase.google.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/firebase/firebase-icon.svg" alt="firebase" width="40" height="40"/> </a> <a href="https://cloud.google.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/google_cloud/google_cloud-icon.svg" alt="gcp" width="40" height="40"/> </a> <a href="https://git-scm.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="git" width="40" height="40"/> </a> <a href="https://www.java.com" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="java" width="40" height="40"/> </a> <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"/> </a> <a href="https://kotlinlang.org" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/kotlinlang/kotlinlang-icon.svg" alt="kotlin" width="40" height="40"/> </a> <a href="https://www.linux.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" alt="linux" width="40" height="40"/> </a> <a href="https://www.mathworks.com/" target="_blank" rel="noreferrer"> <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Matlab_Logo.png" alt="matlab" width="40" height="40"/> </a> <a href="https://www.mongodb.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original-wordmark.svg" alt="mongodb" width="40" height="40"/> </a> <a href="https://www.mysql.com/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="mysql" width="40" height="40"/> </a> <a href="https://nodejs.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original-wordmark.svg" alt="nodejs" width="40" height="40"/> </a> <a href="https://opencv.org/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/opencv/opencv-icon.svg" alt="opencv" width="40" height="40"/> </a> <a href="https://pandas.pydata.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/2ae2a900d2f041da66e950e4d48052658d850630/icons/pandas/pandas-original.svg" alt="pandas" width="40" height="40"/> </a> <a href="https://postman.com" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/getpostman/getpostman-icon.svg" alt="postman" width="40" height="40"/> </a> <a href="https://www.python.org" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="python" width="40" height="40"/> </a> <a href="https://pytorch.org/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg" alt="pytorch" width="40" height="40"/> </a> <a href="https://reactjs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original-wordmark.svg" alt="react" width="40" height="40"/> </a> <a href="https://reactnative.dev/" target="_blank" rel="noreferrer"> <img src="https://reactnative.dev/img/header_logo.svg" alt="reactnative" width="40" height="40"/> </a> <a href="https://www.sqlite.org/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/sqlite/sqlite-icon.svg" alt="sqlite" width="40" height="40"/> </a> <a href="https://tailwindcss.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" alt="tailwind" width="40" height="40"/> </a> <a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" alt="typescript" width="40" height="40"/> </a> <a href="https://unity.com/" target="_blank" rel="noreferrer"> <img src="https://www.vectorlogo.zone/logos/unity3d/unity3d-icon.svg" alt="unity" width="40" height="40"/> </a> <a href="https://vuejs.org/" target="_blank" rel="noreferrer"> <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/vuejs/vuejs-original-wordmark.svg" alt="vuejs" width="40" height="40"/> </a> </p>

<p><img align="left" src="https://github-stats-extended.vercel.app/api/top-langs?username=tonyguo30&locale=en&layout=compact" alt="tonyguo30" /></p>

<p>&nbsp;<img align="center" src="https://github-stats-extended.vercel.app/api?username=tonyguo30&show_icons=true&locale=en" alt="tonyguo30" /></p>

<p><img align="center" src="https://streak-stats.demolab.com/?user=tonyguo30" alt="tonyguo30" /></p>

<h3 align="left">3D Contributions:</h3>
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-green.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-green.svg" />
    <img src="./profile-3d-contrib/profile-night-green.svg" alt="3D contribution graph" width="100%" />
  </picture>
</p>
