# Ontological architecture

Namespace: `urn:scp-airf:v1:` (local identifier, not a live site). Both RDF files are equivalent serializations of the same graph. The embedded JSON-LD context avoids a remote context dependency.

Class types include Concept, CanonicalDefinition, SupportingConcept, Axiom, GuidingPrinciple, ScopedRelationship, Chapter, OpenQuestion, Claim, Reference, ArgumentPattern, Scenario and Framework. Relationships are first-class records using subjectConcept, predicateLabel, objectConcept, supportedBy and assertionScope. `predicateLabel` is descriptive text, not an executable predicate or asserted universal triple. `supportedBy` links to axioms or the guiding principle; it does not mean a scientific proof exists. The graph is lightweight RDF/RDFS and is not a complete OWL ontology or automated proof system. Canonical JSON is the complete structured record; RDF emphasizes searchable relationships and provenance.

Local URNs can be mapped to author-approved persistent HTTPS identifiers if the project is publicly archived. Do not change stable IDs or silently reinterpret axioms during migration.
