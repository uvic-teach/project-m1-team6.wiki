# Documentation Roadmap and Overview

This section is intended to describe how the documentation is organized and help readers of this document find desired information quickly. 

## Purpose and Scope


## How the Documentation is Organized


## How a View is Documented
This section describes the standard organization of the architectural views included in this document. Each view is documented using five main categories; Primary Presentation, Element Catalog, Context Diagram, Variability Guide, and Rationale. See their descriptions below:
 
Primary Presentation
The non-graphical representation, often a diagram, that shows the elements and relations in the respective view. 

Element Catalog
This section includes information on each element included in Primary Presentation. 
Additional information and properties on each element that is not described in the Primary Presentation section will be detailed in this section. 
This can include ... interface specifications and behaviour diagrams.

Context Diagram
TODO: Add here a context diagram that graphically shows the scope of the part of the system represented by this view. A context diagram typically shows the part of the system as a single, distinguished box in the middle surrounded by other boxes that are the external entities. Lines show the relations between the part of the system and the external entities.

Variability Guide
TODO: Describe here any variability mechanisms used in the portion of the system shown in this view, along with how and when (build time, deploy time, run time) those mechanisms may be exercised.

Examples of variability include: optional components (e.g., plug-ins, add-ons); configurable replication of components and connectors; selection among different implementations of an element or different vendors; parameterized values set in build flags, .properties files, .ini files, or other config files.

Rationale
TODO: Describe here the rationale for any significant design decisions whose scope is limited to this view. Also describe any significant rejected alternatives. This section may also indicate assumptions, constraints, results of analysis and experiments, and architecturally significant requirements that affect the view.

Related Views
TODO: Add here links to the parent view and to any children (i.e., refined) views, if they exist.