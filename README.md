<div align="center">

# Pedro Praxedes

### Software Developer & Computer Science Instructor  
**M.Sc. Student in Computer Science (UEL) | Database Specialist | Oracle APEX Certified | English B2/C1 (TOEIC L&R 875 · Writing C1)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fpedropraxedes03-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pedropraxedes03)
[![Currículo Lattes](https://img.shields.io/badge/Curr%C3%ADculo_Lattes-CNPq-003366?style=flat-square)](http://lattes.cnpq.br/6198942385509678)
[![Oracle Certified](https://img.shields.io/badge/Oracle_APEX-Certified_Professional_(1Z0--771)-C74634?style=flat-square&logo=oracle&logoColor=white)](#forma%C3%A7%C3%A3o-acad%C3%AAmica--certifica%C3%B5es--education--certifications)
[![TOEIC B2/C1](https://img.shields.io/badge/TOEIC-L%26R_875_(B2)_%C2%B7_Writing_23%2F25_(C1)-146C54?style=flat-square)](#forma%C3%A7%C3%A3o-acad%C3%AAmica--certifica%C3%B5es--education--certifications)

</div>

---

## Sobre | About

**PT-BR:** Desenvolvedor de Software (desde 2021), Especialista em Banco de Dados e Professor de Computação (desde 2024). Mestrando em Ciência da Computação na **Universidade Estadual de Londrina (PPGCC/UEL)** com pesquisa em Processamento de Linguagem Natural (PLN) e Análise de Sentimentos e Emoções, Bacharel em Ciência da Computação pela **UNESPAR** (com 366h de monitoria em *Linguagens Formais e Autômatos*) e Licenciado em Matemática.

**EN:** Software Developer (since 2021), Database Specialist, and Computer Science Instructor (since 2024). Currently pursuing an **M.Sc. in Computer Science at UEL (PPGCC/UEL)** researching Natural Language Processing (NLP) and Sentiment/Emotion Analysis, holding a B.Sc. in Computer Science from **UNESPAR** (366h Teaching Assistantship in *Formal Languages & Automata*) and a Teaching Degree in Mathematics.

**Core Stack:** `Java` · `Kotlin` · `Python` · `TypeScript` · `React` · `Node.js` · `PostgreSQL / Oracle / SQLite` · `Oracle APEX` · `Android SDK` · `Firebase`

---

## Projetos Principais | Selected Engineering Projects

| Projeto / Repository | Stack | Resumo Técnico (PT-BR / EN) | Acesso |
| :--- | :--- | :--- | :--- |
| **[`sql-internals-lab`](https://github.com/pedropraxedes03/sql-internals-lab)** | `TypeScript` `React` `B+Tree` `WAL` | **PT:** Motor de armazenamento relacional interativo com páginas *slotted* B+Tree (*splits* e *range scan*), *Buffer Pool* (LRU/Clock), recuperação de falhas via *Write-Ahead Log* (ARIES) e comparador de custo de planos.<br>**EN:** Interactive relational storage engine featuring slotted B+Tree pages, LRU/Clock buffer pool, ARIES WAL crash recovery, and access-path cost planner. | [Live Demo](https://pedropraxedes03.github.io/sql-internals-lab/) |
| **[`webhook-relay-ops`](https://github.com/pedropraxedes03/webhook-relay-ops)** | `TypeScript` `Node.js` `SQLite` `Web Crypto` | **PT:** Despachante resiliente de webhooks e fila durável com assinatura `HMAC-SHA256`, chaves de idempotência (`409` em conflito), *Token Bucket*, *Circuit Breaker*, *backoff* exponencial com *jitter* e DLQ.<br>**EN:** Resilient webhook dispatcher and durable queue with `HMAC-SHA256` signing, idempotency keys, token-bucket rate limiting, circuit breaker, and DLQ replay. | [Live Demo](https://pedropraxedes03.github.io/webhook-relay-ops/) |
| **[`affect-nlp-inspector`](https://github.com/pedropraxedes03/affect-nlp-inspector)** | `Python` `TypeScript` `TF-IDF` `NLP` | **PT:** Pipeline bilíngue (PT-BR/EN) de PLN e análise afetiva com detecção sintática de escopo de negação, intensificadores, avaliação Macro-F1 e inspetor de atribuição *log-odds* por token.<br>**EN:** Bilingual explainable sentiment & cognitive-affect NLP pipeline with syntactic negation scopes, Python evaluation suite, and token-level attribution workbench. | [Live Demo](https://pedropraxedes03.github.io/affect-nlp-inspector/) |
| **[`soprap-gestao-ong`](https://github.com/pedropraxedes03/soprap-gestao-ong)** | `TypeScript` `React` `Node.js` `SQL` | **PT:** Caderno operacional Full-Stack para gestão de lares temporários, animais resgatados, castrações, adoções e mantimentos da ONG SOPRAP (Apucarana/PR), com API REST e views analíticas SQL.<br>**EN:** Full-Stack civic operations ledger for foster homes, animal rescues, adoptions, and supply allocation (Node.js `node:sqlite` + PostgreSQL/Oracle DDL). | [Live Demo](https://pedropraxedes03.github.io/soprap-gestao-ong/) |
| **[`automa-tutor-lab`](https://github.com/pedropraxedes03/automa-tutor-lab)** | `TypeScript` `React` `SVG` `BFS` | **PT:** Bancada visual para construção, minimização e depuração em fita de AFD, AFN e $\varepsilon$-AFN, com verificador de equivalência e geração automática do menor contraexemplo via BFS.<br>**EN:** Technical drafting workbench for DFA/NFA/$\varepsilon$-NFA simulation, Moore minimization, and automated shortest-counterexample generation via BFS. | [Live Demo](https://pedropraxedes03.github.io/automa-tutor-lab/) |
| **[`pytutor-code-evaluator`](https://github.com/pedropraxedes03/pytutor-code-evaluator)** | `Python` `AST` `Sandbox` `HTTP API` | **PT:** Corretor automatizado de código Python sem dependências externas com inspeção estática `ast` (McCabe, profundidade de laços e bloqueio de segurança), subprocesso isolado e console *split-IDE*.<br>**EN:** Zero-dependency Python code autograder with static `ast` complexity/security inspection, isolated subprocess sandbox, and split-IDE web console. | [Repositório](https://github.com/pedropraxedes03/pytutor-code-evaluator) |
| **[`db-disk-to-memory-bench`](https://github.com/pedropraxedes03/db-disk-to-memory-bench)** | `Java 17` `JDBC` `HikariCP` `SQL` | **PT:** Suíte reproduzível de benchmark (*Do Disco à Memória*) medindo B-Tree em disco, WAL e *In-Memory*, *batching* transacional e índices cobridores (`p50/p95/p99`) + scripts Oracle e PostgreSQL.<br>**EN:** Reproducible Java/JDBC & SQL benchmark suite comparing disk B-Tree, WAL, and in-memory storage, batching, and covering indexes. | [Repositório](https://github.com/pedropraxedes03/db-disk-to-memory-bench) |
| **[`notispar-unespar`](https://github.com/pedropraxedes03/notispar-unespar)** | `Kotlin` `Android` `MVVM` `Firebase` | **PT:** Aplicativo Android nativo de notícias e comunicados acadêmicos da UNESPAR Apucarana com arquitetura limpa Repository, ViewBinding, Firebase Auth, Cloud Firestore e Live Preview interativo.<br>**EN:** Native Android campus news app built in Kotlin with Repository architecture, ViewBinding, Firebase Auth, Cloud Firestore rules, and interactive Live Preview. | [Live Preview](https://pedropraxedes03.github.io/notispar-unespar/) |
| **[`foco-mania-tdah`](https://github.com/pedropraxedes03/foco-mania-tdah)** | `Kotlin` `Java` `TypeScript` `Assistive UX` | **PT:** Jogo sério voltado ao apoio na aprendizagem de crianças com TDAH (TCC UNESPAR & SECOMP 2024), com confirmação anti-impulsividade, reforço positivo sem punição e edição web jogável.<br>**EN:** Assistive serious game supporting children with ADHD (UNESPAR Thesis & SECOMP 2024), featuring anti-impulsivity confirmation UX, zero-punishment feedback, and playable web edition. | [Live Demo](https://pedropraxedes03.github.io/foco-mania-tdah/) |
| **[`rsl-tdah-analise-sentimentos`](https://github.com/pedropraxedes03/rsl-tdah-analise-sentimentos)** | `LaTeX` `PRISMA 2020` `NLP` | **PT:** Revisão Sistemática da Literatura (PRISMA 2020) sobre Análise de Sentimentos e Emoções em Linguagem Natural relacionada ao TDAH (Mestrado PPGCC/UEL).<br>**EN:** PRISMA 2020 Systematic Literature Review on NLP Sentiment & Emotion Analysis in ADHD (M.Sc. Computer Science — PPGCC/UEL). | [Pesquisa](https://github.com/pedropraxedes03/rsl-tdah-analise-sentimentos) |

---

## Formação Acadêmica & Certificações | Education & Certifications

- **Mestrado em Ciência da Computação** (*M.Sc. Student in Computer Science*) — **UEL** (*PPGCC/UEL*)
- **Bacharelado em Ciência da Computação** (*B.Sc. in Computer Science*) — **UNESPAR**
- **Licenciatura em Matemática** (*Teaching Degree in Mathematics*) — **UniPlena**
- **Especializações Lato Sensu:** Banco de Dados — 700h (**FAAL**) · Métodos e Técnicas de Ensino (**UTFPR**) · Docência do Ensino Superior & Coordenação Pedagógica (**UniPlena**)
- **Certificações Oficiais:** **Oracle APEX Cloud Developer Certified Professional** (`1Z0-771`) · **TOEIC Listening & Reading `875 / 990`** (*CEFR B2*) · **TOEIC Link Speaking & Writing `21 / 25`** (*CEFR B2 Overall · Writing `23/25` CEFR C1 · Speaking `19/25` CEFR B2*)
