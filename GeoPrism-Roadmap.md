The current GeoPrism roadmap is primarily aligned with the feature enhancements funded by our government agency customers.
 
# Fiscal Year 2026
 
## Enhance Provenance Metadata
Users need an interface to specify or link to provenance metadata during import. Additionally, there should be a clear distinction between data imported from published sources in the data catalog and supplemental data not found in such catalogs but computed to establish relationships in the graph. For instance, GIS professionals may need to calculate relationships, such as connecting population with hydrography, that do not yet exist. The GKI should capture enough information to differentiate these values from those originating from the data catalog. By capturing this type of provenance metadata as a first-order object abstraction, it can be published to enable others to use it according to the data mesh pattern. TerraFrame’s participation in the OSPD project will help inform how this provenance metadata should be specified using emerging OGC standards, such as OGC Building Blocks and Rainbow.
 
## Improve Data Import Usability and Transparency
Provide users with the capability to track and gain visibility into the imported data. This should encompass a breakdown by data source, the quantity of data imported from each source, and the changes made. Additionally, this visibility should allow users to view, for each source, what was imported from another data source, categorized by the period of validity and versioning. Currently, obtaining this information requires writing a graph query against the database. Additionally, enhance the user experience for importing data, including support for additional import types, such as JSON-LD.
 
## Kaleidoscope Assistant Usability Enhancements
Improve visibility and granularity of the answers provided by an LLM when using Geo-GraphRAGs. Provide better visibility into the datasets that comprise the answer and enable navigation of the underlying spatial knowledge graph.
 
## Unique Graph and Source Identifiers
Continue work on a strategy for a universally unique identifier (UUID) for geo-objects in the graph. Introduce support for storing source identifiers relative to the data source to simplify graph population. Consult with the OGC community.  
 
## Enumerations, Taxonomies, and Ontologies
Implement support for Concept Sets (Enumerations, Taxonomies, and Ontologies) to classify Geo-Objects and Geo-Object classes. Refactor support for change over time and for publishing graphs into a root-level abstraction that can be inherited by Geo-Objects, Concept Sets, and Assertions (Business attributes).
 
## Documentation
Further refine and document the process for populating SKGs in a way that is repeatable and scalable. Documentation, tutorials, test data, and a Jupyter Notebook (or an equivalent for reproducibility) should be developed so that entities can create their own SKGs that are interoperable by location. The resulting SKGs should be publishable and discoverable by the wider community.

 
# Fiscal Year 2027
 
## Improve Support for Edge Creation
Explore potential solutions for migrating the required edge interaction calculations associated with user uploads to a backend, server-side processing workflow capable of leveraging scalable cloud compute resources. The current upload process requires end users to manually calculate edge interactions against all previously uploaded data sources before uploading, which introduces the potential for user error and erroneous data submissions.
 
## Improved Graph Analysis
Add support for multi-pass decision support and weighted graph analysis for use cases such as site selection. 
 
## Discrete Global Grid System (DGGS) - approval pending
DGGS collections are optimal for creating RAGs for aggregate and statistical data, whereas spatial knowledge graphs are optimal for networks of features, leveraging geospatial semantic associations to create Geo-GraphRAGs. Implement a DGGS indexing approach on spatial knowledge graphs to improve performance in determining the intersection between DGGS zones and Geo-Objects. 
