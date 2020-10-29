# Codex Find

This page will go into detail on how the Find function works. Find is how you can construct queries to get answers without having to write long and completed graql statements. Find has different conditions based on the attribute type you are filtering on as well.

## Find All of a concept

To get all data of a concept, simply pass in the concept. 
```
# Find all companies
ans = codexkg.find("Company")

logging.info(ans)
```


## Find Concept with an attribute condition

You can find concepts and filter by attribute condition. Depending on the data type of the attribute different conditions are available to use. 

### String attributes


#### Equals

Find concept with a STRING_ATTRIBUTE that equals VALUE

```Python
# Find Companies that has a name equal to Google
ans = codexkg.find(
    concept="Company",
    concept_attrs=["name"],
    concept_conds=["equals"],
    concept_values=["Google"],
 )
```


#### Not Equals

Find concept with a STRING_ATTRIBUTE that does not equal VALUE

```Python
# Find Companies that has a name not equal to Google
ans = codexkg.find(
    concept="Company",
    concept_attrs=["name"],
    concept_conds=["not equals"],
    concept_values=["Google"],
 )
```


#### Contains

Find concept with a STRING_ATTRIBUTE that contains VALUE

```Python
# Find Companies that has a name contains oog
ans = codexkg.find(
    concept="Company",
    concept_attrs=["name"],
    concept_conds=["contains"],
    concept_values=["oog"],
 )
```

#### Not Contains

Find concept with a STRING_ATTRIBUTE that does not contains VALUE

```Python
# Find Companies that has a name that does not contain oog
ans = codexkg.find(
    concept="Company",
    concept_attrs=["name"],
    concept_conds=["contains"],
    concept_values=["oog"],
 )
```











