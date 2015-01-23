# Types of uncertainty

- Initial conditions
    - Concentrations of protein and mRNA species
    - Activity states of signaling molecules (e.g., how much AKT is "active"
      in basal conditions?)
- Kinetic rate parameters
- Structural aspects of interactions (which/how many binding sites,
  modification sites)
- Significance of modifications, e.g., which phospho-states are the
  activating ones?
- Significance of complexes. Is binding another protein inhibitory or
  activating?

# Potential inconsistencies

- Site numbering
- Specific vs. generic sites ('Y' vs. 'Y1102')
- Activities ('Kinase' and 'Catalytic' for same enzyme)

For Tsc2, we find a PhosphorylationSerine and a PhosphorylationThreonine at the
same site! So this presumably reflects an error. We need for screen for
inconsistency of this type.

# Protein families

What to do about the following example, in which the BEL corpus contained the
following overlapping statements? Have seen similar things where statements
regarding the family overlap those of specific genes.

    Rule(u'cat_p_HGNC_SOS1_directlyIncreases_gtp_p_HGNC_KRAS',
         SOS1(Catalytic='active') + KRAS(GtpBound='inactive') >>
         SOS1(Catalytic='active') + KRAS(GtpBound='active'), kf_gef),

    Rule(u'cat_p_PFH_SOS_Family_directlyIncreases_gtp_p_HGNC_NRAS',
         SOS_Family(Catalytic='active') + NRAS(GtpBound='inactive') >>
         SOS_Family(Catalytic='active') + NRAS(GtpBound='active'), kf_gef),

When protein families appear in BEL statements, these are currently getting
converted into monomers in the resulting PySB model. Instead, these should
mapped onto representative monomers in same way. An interesting use case for
a MetaKappa inheritance-type mechanism.

# Other issues 

Histone_H3_Family has methylation at position 27 but the residue type is not specified? (it is, but it's not in the name of the modification).

    proteinAbundance(MGI:Akt1,proteinModification(P,S,473)) directlyIncreases
    proteinAbundance(MGI:Foxo1,proteinModification(P,T,24))

In this case, it probably should be the kinase activity of the modprot abundance.  Especially because it is  "directlyIncreases", so a mechanism is being asserted.  Perhaps should detect that a phosphorylation is being referred to and require that a kinase activity on the left hand side is being specified implicitly.

Perhaps for starters, we could assert that only activities, not abundances, could be candidates for rules.

