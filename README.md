# Rfam Database Analysis

This repository contains SQL queries and analysis for the Rfam Public MySQL Database, focusing on RNA family data exploration.

## Database Connection Details

```bash
mysql --user rfamro --host mysql-rfam-public.ebi.ac.uk --port 4497 --database Rfam
```

---

## Question A: How many types of tigers can be found in the taxonomy table of the dataset? What is the "ncbi_id" of the Sumatran Tiger?

### Approach
I started by exploring the taxonomy table structure to understand how species data is organized. The hint mentioned using "biological name," so I searched for entries containing "tigris" (the species name for tigers).

```sql
-- First, I explored what tiger-related entries exist
SELECT ncbi_id, species, tax_string 
FROM taxonomy 
WHERE species LIKE '%tigris%' 
   OR tax_string LIKE '%tigris%'
LIMIT 10;
```

```sql
-- Refined to get only actual Panthera tigris species (real tigers)
SELECT ncbi_id, species, tax_string 
FROM taxonomy 
WHERE species LIKE 'Panthera tigris%'
ORDER BY species;
```

### Answer
- **Number of tiger types:** 8 types
- **Sumatran Tiger ncbi_id:** 9695

---

## Question B: Find all the columns that can be used to connect the tables in the given database.

### Approach
I systematically examined each main table's structure using `DESCRIBE` commands to identify primary and foreign keys that enable table joins.


```sql
-- Examined structure of each key table
DESCRIBE family;
DESCRIBE rfamseq;
DESCRIBE full_region;
DESCRIBE taxonomy;
DESCRIBE clan;
DESCRIBE clan_membership;
```

### Answer: Connection Columns

1. **`rfam_acc`** - Primary connector for RNA families
   - Links: family ↔ full_region ↔ clan_membership

2. **`rfamseq_acc`** - Sequence identifier  
   - Links: rfamseq ↔ full_region

3. **`ncbi_id`** - Taxonomy identifier
   - Links: rfamseq ↔ taxonomy

4. **`clan_acc`** - Clan grouping identifier
   - Links: clan ↔ clan_membership

**Database Relationship Flow:**
```
family → full_region → rfamseq → taxonomy
   ↓
clan_membership → clan
```

---

## Question C: Which type of rice has the longest DNA sequence?

### Approach
I first explored rice species in the taxonomy table, then joined with rfamseq to find sequence lengths. The hint specified using both rfamseq and taxonomy tables.

```sql
-- Found all rice-related species (Oryza genus)
SELECT ncbi_id, species, tax_string 
FROM taxonomy 
WHERE tax_string LIKE '%Oryza%' 
   OR species LIKE '%Oryza%'
ORDER BY species;
```

### Final Query
```sql
-- Joined taxonomy with rfamseq to get sequence lengths
SELECT 
    t.ncbi_id,
    t.species,
    rs.rfamseq_acc,
    rs.length as sequence_length
FROM rfamseq rs
JOIN taxonomy t ON rs.ncbi_id = t.ncbi_id
WHERE t.tax_string LIKE '%Oryza%' 
   OR t.species LIKE '%Oryza%'
ORDER BY rs.length DESC
LIMIT 5;
```

### Answer
**Oryza granulata** has the longest DNA sequence with **80,745,213 base pairs** (sequence accession: SPHZ02000001.1)

---

## Question D: 
### Paginate a list of family names and their longest DNA sequence lengths (descending order) where only families with DNA sequences > 1,000,000 are included. Return page 9 with 15 results per page.

### Approach
This required a complex multi-table join with aggregation and pagination. I built the query step by step:

1. **Basic Join:** Connected family → full_region → rfamseq tables
2. **Filtering:** Applied length > 1,000,000 condition  
3. **Aggregation:** Grouped by family and found MAX(length)
4. **Pagination:** Calculated page 9 offset (8 pages × 15 = 120)

#### Step 1: Basic Join Verification
```sql
-- Tested basic three-table join structure
SELECT 
    f.rfam_acc,
    f.rfam_id,
    rs.length
FROM family f
JOIN full_region fr ON f.rfam_acc = fr.rfam_acc
JOIN rfamseq rs ON fr.rfamseq_acc = rs.rfamseq_acc
WHERE rs.length > 1000000
LIMIT 5;
```

#### Step 2: Aggregation Testing
```sql
-- Added grouping and MAX function
SELECT 
    f.rfam_acc,
    f.rfam_id,
    MAX(rs.length) as max_sequence_length
FROM family f
JOIN full_region fr ON f.rfam_acc = fr.rfam_acc
JOIN rfamseq rs ON fr.rfamseq_acc = rs.rfamseq_acc
WHERE rs.length > 1000000
GROUP BY f.rfam_acc, f.rfam_id
ORDER BY max_sequence_length DESC
LIMIT 10;
```

### Final Paginated Query
```sql
-- Page 9 calculation: (page_number - 1) * results_per_page = (9-1) * 15 = 120
SELECT 
    f.rfam_acc as family_accession_id,
    f.rfam_id as family_name,
    MAX(rs.length) as max_sequence_length
FROM family f
JOIN full_region fr ON f.rfam_acc = fr.rfam_acc
JOIN rfamseq rs ON fr.rfamseq_acc = rs.rfamseq_acc
WHERE rs.length > 1000000
GROUP BY f.rfam_acc, f.rfam_id
ORDER BY max_sequence_length DESC
LIMIT 15 OFFSET 120;
```

### Answer
Page 9 contains 15 families with sequence lengths ranging from 836,514,780 bp to 801,256,715 bp.

**Key Results from Page 9:**
- snoZ278 (RF00201): 836,514,780 bp
- snoR80 (RF01224): 836,514,780 bp  
- Plant_U3 (RF01847): 836,514,780 bp
- ...continuing through...
- snoZ159 (RF00160): 801,256,715 bp

---


