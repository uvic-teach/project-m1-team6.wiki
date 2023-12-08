# Documentation Roadmap and Overview

This section is intended to describe how the documentation is organized and help readers of this document find desired information quickly. Start here and use the Architecture Documentation Sidebar to navigate through the sections of the review package.

## Purpose and Scope
This Architecture Documentation Package aims to provide a comprehensive and insightful overview of the Mrs ED healthcare service system. Mrs ED is an online healthcare system that provides users with the ability to complete a virtual triage, view wait-times at nearby emergency departments, and book appointments at an ED of their choosing. The software architecture of this system consists of three critical microservices - User Management, ED Services, and Appointment Booking. This document includes information on the vital aspects of Mrs ED's software architecture, with the purpose of providing readers with a detailed understanding of the system's functionality and structure.

## How the Documentation is Organized
The Architectural Documentation Package of this system is organized into the following sections:
 
**Documentation Roadmap and Overview**:
This section serves as the document's entry point, offering readers an introduction and guidance. It outlines the document's structure, purpose, and intended audience. Readers are encouraged to begin here for a comprehensive overview and understanding of how the document is organized.

**Architecture Background**:
The Architecture Background section provides valuable insights into the historical context and rationale behind the software architecture. It explains the constraints, influences, and external factors that have shaped the current architectural design. Major architectural methodologies applied in the system are discussed, providing a comprehensive background for readers.

**Views and Mapping Between Views**:
This section delves into the core of the software architecture, presenting different views for a thorough understanding. Main sections including Primary Presentation, Element Catalog, Context Diagrams, Variability Guide, and Rationale, are detailed. Readers are guided on how these views relate to and complement each other, forming a comprehensive portrayal of the software system.

**Referenced Materials and Glossary and Acronyms**:
The Referenced Materials section serves as a repository for external documents cited in the Software Architecture Document. A glossary is provided, defining architectural elements and relations, ensuring clarity and consistency. The glossary also acts as an index, indicating where each defined term is used within the document, facilitating quick reference for readers.

## How a View is Documented
This section describes the standard organization of the architectural views included in this document. Each view is documented using five main categories; Primary Presentation, Element Catalog, Context Diagram, Variability Guide, and Rationale. See their descriptions below:
 
_**Primary Presentation**_:
This section presents a visual representation, such as a diagram or non-graphical representation, showcasing the key elements and their relationships in the architectural view.

_**Element Catalog**_:
The Element Catalog provides detailed entries for each element featured in the Primary Presentation. For each element, additional information and properties are provided, which includes four main subsections; Elements and their Properties, Relations and their Properties, Element Interfaces, and Element Behaviour.

_**Context Diagram**_:
This section includes a diagram illustrating the scope of the system within the architectural view. It distinguishes the focal part of the system and its relationships with external entities.

_**Variability Guide**_:
This section includes descriptions of mechanisms allowing variability within the system, along with how and when these mechanisms may be exercised. Examples include optional components and configurable replication.

_**Rationale**_:
This section includes a comprehensive explanation of significant design decisions specific to the represented view. This includes reasoning behind decisions, rejected alternatives, assumptions, constraints, results of analysis and experiments, and detailing of significant requirements that influenced design choices.

Related Views
TODO: Add here links to the parent view and to any children (i.e., refined) views, if they exist.