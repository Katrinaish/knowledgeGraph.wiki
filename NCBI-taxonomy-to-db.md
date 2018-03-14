**Data URL:** ftp://ftp.ncbi.nlm.nih.gov/pub/taxonomy/new_taxdump/

**Entries in Data:** 

names.dmp 2369885

nodes.dmp 1682712

**Data format:** text

**Preprocessing:**

removed commas, double quotes

**Procedure:**

1. convert text file to csv

1. convert csv to db table

**Scripts:**

https://github.com/Katrinaish/knowledgeGraph/tree/master/ncbi_taxonomy_to_db

**Mappings:**

https://github.com/Katrinaish/knowledgeGraph/blob/master/ncbi_taxonomy_to_db/ncbiTax_to_db.docx


**db table name:db entries in table**

uniprot_tax_edges: 1682712

tax_vertices: 1682712
