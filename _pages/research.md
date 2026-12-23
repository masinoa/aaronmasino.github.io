---
layout: single
title: "Research"
description: "Research on knowledge-informed representation learning, inference under incomplete information, and sequential decision-making for scientific discovery."
permalink: /research/
author_profile: true
---

*Knowledge-informed AI for scientific discovery and decision-making*

## Research overview

Modern artificial intelligence has achieved remarkable capabilities through learning patterns from large observational datasets. For many important scientific problems, however, observations are sparse, heterogeneous, and incomplete, while substantial scientific knowledge exists independently of the data available for model development.

My research is motivated by a fundamental question: **how can artificial intelligence learn from both observational data and established scientific knowledge to support inference, discovery, and decision-making under incomplete information?**

A guiding principle of my research is that scientific knowledge should influence not only how we interpret the outputs of AI systems, but also what those systems represent, how they learn, how they reason, and how they determine what information to acquire next.

I investigate these questions through three interconnected areas of methodological research: knowledge-informed representation learning, inference under incomplete information, and sequential decision-making.

## Conceptual research framework

{% comment %}The sidebar layout from 925px to 1279px leaves a narrower content column than the tablet layout.{% endcomment %}
<figure>
  <picture style="display: block; width: 100%; text-align: center;">
    <source media="(width &lt; 48em), (57.8125em &lt;= width &lt; 80em)" srcset="{{ '/images/research-framework-mobile.svg' | relative_url }}" width="440" height="1000">
    <img src="{{ '/images/research-framework.svg' | relative_url }}" width="1200" height="670" style="width: auto; height: auto;" alt="Observational data and scientific knowledge inform representation learning, inference and reasoning, and sequential decision-making. New evidence feeds back into observations; interpretability, uncertainty, and reliability apply throughout. The framework supports scientific discovery and decision support.">
  </picture>
  <figcaption>Figure 1. A conceptual framework for knowledge-informed AI. Observational data and structured scientific knowledge inform representation learning, inference, and sequential decision-making. The acquisition of new evidence enables an iterative process of scientific discovery and decision support.
    <br><a href="{{ '/images/research-framework.svg' | relative_url }}" style="color: inherit;">View the full-size framework (SVG)</a>
  </figcaption>
</figure>

## Knowledge-informed representation learning

The effectiveness of an AI system depends in part on how it represents information. Conventional machine learning approaches primarily learn representations from statistical relationships within observational data. In scientific domains, however, important relationships may be known a priori through established theories, ontologies, functional networks, anatomical organization, or other forms of structured knowledge.

My research investigates how such knowledge can be incorporated into model architectures, representations, and learning objectives. I am interested in developing scientifically meaningful inductive biases that enable AI systems to learn useful representations when observational data alone are insufficient.

Central research questions include how scientific knowledge can be represented computationally, how different forms of knowledge and observational data can be integrated, and under what conditions knowledge-informed learning improves model performance, interpretability, and generalizability.

This research builds upon my earlier work using the semantic structure of the Human Phenotype Ontology to prioritize candidate disease genes. More recently, my group has extended these ideas through graph representation learning methods that integrate biological networks and clinical phenotype knowledge to capture relationships among diseases.

**Representative work:**

- [Clinical phenotype-based gene prioritization: an initial study using semantic similarity and the human phenotype ontology](https://pubmed.ncbi.nlm.nih.gov/25047600/) (2014).
- [PhenoGnet: A Graph-Based Contrastive Learning Framework for Disease Similarity Prediction](https://doi.org/10.48550/arXiv.2509.14037) (2025 preprint).

## Inference under incomplete information

Many scientific and clinical problems require conclusions to be drawn from evidence that is incomplete, uncertain, or changing over time. Important variables may be unobserved, observations may differ in precision and reliability, and conventional classifications may obscure meaningful underlying structure.

My research investigates computational methods for integrating heterogeneous evidence, identifying latent relationships, and making meaningful inferences despite these limitations.

I am particularly interested in how structured scientific knowledge can complement observational evidence, how AI systems can distinguish missing information from evidence of absence, and how the limitations of available evidence should influence the conclusions drawn by a model.

My previous work in this area has included early disease recognition from longitudinal clinical data, automated discovery of shared phenotypes among individuals with undiagnosed conditions, and unsupervised learning to identify clinically meaningful patient subtypes.

These studies also motivate a broader interest in the reliability of AI systems and the relationship between predictive performance, model design, and the information needs of their intended users.

**Representative work:**

- [Machine learning models for early sepsis recognition in the neonatal intensive care unit using readily available electronic health record data](https://pubmed.ncbi.nlm.nih.gov/30794638/) (2019).
- [Unsupervised machine learning reveals novel traumatic brain injury patient phenotypes with distinct acute injury profiles and long-term outcomes](https://pubmed.ncbi.nlm.nih.gov/32008422/) (2020).
- [Automated Shared Phenotype Discovery in Undiagnosed Cohorts for Rare Disease Research](https://pubmed.ncbi.nlm.nih.gov/40191800/) (2024).
- [Aligning prediction models with clinical information needs: infant sepsis case study](https://doi.org/10.1093/jamiaopen/ooaf015) (2025).

## Sequential decision-making and scientific discovery

Scientific inquiry and clinical decision-making are inherently iterative processes. Initial observations motivate hypotheses, which in turn inform decisions about what additional information to acquire. New evidence may strengthen, revise, or reject those hypotheses and guide subsequent actions.

A developing direction of my research program is to investigate how AI systems can support this iterative process.

Rather than treating AI exclusively as a means of answering predefined questions, I am interested in developing computational frameworks that can help determine which questions, observations, or experiments should come next.

This requires investigating how scientific objectives, existing knowledge, available evidence, uncertainty, and possible actions can be represented in ways that support sequential reasoning and decision-making. It also raises questions about how specialized AI models and computational tools can be coordinated to address complex scientific objectives.

My longer-term goal is to develop knowledge-informed AI systems that contribute not only to prediction and inference but also to the generation of testable hypotheses and the design of informative investigations.

## Biomedical applications

Biomedicine is the principal application domain of my research and provides a particularly rich setting in which to investigate these methodological questions.

My current work emphasizes rare genetic disorders, for which observational data are often limited, clinical presentations are heterogeneous, and existing knowledge of biological and disease mechanisms is incomplete. These characteristics motivate the development of AI methods that effectively integrate clinical observations, genomic information, and structured biological knowledge.

Research in my group encompasses computational phenotyping, disease representation learning, biomedical knowledge graphs, and approaches to improving rare disease recognition and diagnosis.

My broader biomedical research experience includes clinical prediction, electronic health record analysis, patient phenotyping, digital health, and clinically meaningful AI model development. These experiences provide a foundation for evaluating computational methods in the context of real scientific and clinical information needs.

## Research collaborations

Although biomedicine is my primary application domain, the methodological questions motivating my research extend across scientific disciplines.

I welcome opportunities to collaborate with researchers interested in integrating scientific knowledge with AI, learning from incomplete or heterogeneous information, and developing computational approaches to scientific reasoning, discovery, and decision-making.

For information about ongoing research projects, research group members, and laboratory resources, please visit the [Masino Lab](https://masinolab.com).

My scholarly contributions are available through the [bibliography in my CV]({{ "/cv/" | relative_url }}#bibliography), [Google Scholar](https://scholar.google.com/citations?user=9nQmHUIAAAAJ&hl=en), and [ORCID](https://orcid.org/0000-0002-2684-0548).
