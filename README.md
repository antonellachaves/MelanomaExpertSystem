# Melanoma Expert System

## Project Overview

This project was developed as part of the Biomedical Engineering degree at Universidad CEU San Pablo.

The aim is to develop a rule-based expert system for patients previously diagnosed with cutaneous melanoma, supporting melanoma classification and clinical decision-making.

## Main Functionalities

- TNM classification and melanoma staging according to the AJCC 8th edition criteria.
- Identification of missing clinical information.
- Prevention of clinical recommendations when the classification is incomplete.
- Generation of clinical recommendations based on melanoma stage and additional clinical information.
- Graphical user interface for entering patient data and visualizing the evaluation results.

The knowledge base contains 82 rules, including classification, missing information, clinical inference, and clinical recommendation rules. The system uses forward chaining as its reasoning mechanism.

## Technologies and Requirements

- Java Development Kit (JDK 17)
- Drools 10.1.0
- Apache Maven
- Java Swing
- IntelliJ IDEA (recommended IDE)

The Maven dependencies are defined in the `pom.xml` file.

## Installation and Execution

1. Download or clone this repository.
2. Open the project in IntelliJ IDEA.
3. Configure JDK 17 as the project SDK.
4. Import the project as a Maven project and wait for the dependencies to load.
5. Locate the `MelanomaExpertSystemGUI.java` class.
6. Run its main method to launch the graphical user interface.

## Clinical Knowledge Sources

The knowledge base was developed using the following clinical publications:

- Papageorgiou et al. (2021). Melanoma: Staging and Follow-Up.
- Garbe et al. (2025). European consensus-based interdisciplinary guideline for melanoma. Part 1: Diagnostics – Update 2024.
- Garbe et al. (2025). European consensus-based interdisciplinary guideline for melanoma. Part 2: Treatment – Update 2024.

## Validation

The system was evaluated using 24 simulated patient cases, covering all ten invasive melanoma stages, the 11 implemented clinical recommendations, and scenarios with missing clinical information.

## Limitations

This system is an academic prototype and is not intended to replace healthcare professionals' clinical judgement. It implements selected clinical recommendations and requires further clinical validation before use in healthcare settings.

## Author

Antonella Chaves Haro

Biomedical Engineering

Universidad CEU San Pablo

2026
