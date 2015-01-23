# Notes on RDF representation of BEL

For example graphs showing how BEL is represented in RDF, see:

http://wiki.openbel.org/display/BEL2RDF/BEL

Documentation for rdflib can be found at

https://rdflib.readthedocs.org

## Problems in the RDF representation

For non-phosphorylation modifications, the RDF representation does not contain
the identity of the amino acid residue at the modification site, e.g.

    catalyticActivity(proteinAbundance(HGNC:HIF1AN)) directlyIncreases proteinAbundance(HGNC:HIF1A,proteinModification(H,N,803))

will have no term for the asparagine (N) residue at position 803.

Similarly, for amino acid substitutions, there is no term at all describing
the substitution! The information about the substitution has to be parsed out
using a regular expression.

## Abundance types

ProteinAbundance
ModifiedProteinAbundance
AbundanceActivity

Note that ModifiedProteinAbundances will be a subset of ProteinAbundances, since all ModifiedProteinAbundances have a ProteinAbundance as a child (via the relationship hasChild).

## Modification types

hasModificationType (has range Activity):
Phosphorylation
PhosphorylationThreonine
PhosphorylationTyrosine
PhosphorylationSerine
Hydroxylation
Acetylation

## Activity types

hasActivityType (has range Activity):
Kinase
Transcription
Phosphatase
Catalytic
GtpBound
Ubiquitination
Activity (?)
