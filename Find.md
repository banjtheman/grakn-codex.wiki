# Codex Find

This page will go into detail on how the Find function works. Find is how you can construct queries to get answers without having to write long and completed graql statements. Find has different conditions based on the attribute type you are filtering on as well.

## Find All of a concept

To get all data of a concept, simply pass in the concept. 
```python
# Find all companies
ans = codexkg.find("Company")

logging.info(ans)
```


## Find Concept with an attribute condition

You can find concepts and filter by attribute condition. Depending on the data type of the attribute different conditions are available to use. 

* concept= The concept you are looking for
* concept_attrs = the concept attributes 
* concept_conds= = the attribute condition 
* concept_values= the condition value

### String attributes

These are the conditions you can use for find on strings.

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

Find concept with a STRING_ATTRIBUTE that does not contain VALUE

```Python
# Find Companies that has a name that does not contain oog
ans = codexkg.find(
    concept="Company",
    concept_attrs=["name"],
    concept_conds=["not contains"],
    concept_values=["oog"],
 )
```


### Numeric attributes

These are the conditions you can use for find on doubles and longs


#### Equals

Find concept with a NUM_ATTRIBUTE that equals VALUE

```Python
# Find Companies that has a budget equal to 100
ans = codexkg.find(
    concept="Company",
    concept_attrs=["budget"],
    concept_conds=["equals"],
    concept_values=[100],
 )
```


#### Not Equals

Find concept with a NUM_ATTRIBUTE that does not equal VALUE

```Python
# Find Companies that has a budget not equal to 100
ans = codexkg.find(
    concept="Company",
    concept_attrs=["name"],
    concept_conds=["not equals"],
    concept_values=[100],
 )
```


#### Greater than

Find concept with a NUM_ATTRIBUTE that is greater than VALUE

```Python
# Find Companies that has a budget greater than 100
ans = codexkg.find(
    concept="Company",
    concept_attrs=["budget"],
    concept_conds=["greater than"],
    concept_values=[100],
 )
```

#### Less than

Find concept with a NUM_ATTRIBUTE that is less than VALUE

```Python
# Find Companies that has a budget less than 100
ans = codexkg.find(
    concept="Company",
    concept_attrs=["budget"],
    concept_conds=["less than"],
    concept_values=[100],
 )
```



### Date attributes

These are the conditions you can use for find on dates

#### On

Find concept with a date that is on VALUE

```Python
# Find Companies with a founding date after 04/01/2020
ans = codexkg.find(
    concept="Company",
    concept_attrs=["founded_on"],
    concept_conds=["on"],
    concept_values=["2020-04-01"],
 )
```

#### Not On

Find concept with a date that is not on VALUE

```Python
# Find Companies with a founding date after 04/01/2020
ans = codexkg.find(
    concept="Company",
    concept_attrs=["founded_on"],
    concept_conds=["not on"],
    concept_values=["2020-04-01"],
 )
```


#### After

Find concept with a date that is after VALUE

```Python
# Find Companies with a founding date after 04/01/2020
ans = codexkg.find(
    concept="Company",
    concept_attrs=["founded_on"],
    concept_conds=["after"],
    concept_values=["2020-04-01"],
 )
```

#### Before

Find concept with a date that is before VALUE

```Python
# Find Companies with a founding date before 04/01/2020
ans = codexkg.find(
    concept="Company",
    concept_attrs=["founded_on"],
    concept_conds=["before"],
    concept_values=["2020-04-01"],
 )
```


#### Between

Find concept with a date that is between VALUES

```Python
# Find Companies with a founding date between 04/01/2020 and 08/01/2020
ans = codexkg.find(
    concept="Company",
    concept_attrs=["founded_on"],
    concept_conds=["between"],
    concept_values=["2020-04-01 2020-08-01"],
 )
```


#### Not Between

Find concept with a date that is not between VALUES

```Python
# Find Companies with a founding date between 04/01/2020 and 08/01/2020
ans = codexkg.find(
    concept="Company",
    concept_attrs=["founded_on"],
    concept_conds=["not between"],
    concept_values=["2020-04-01 2020-08-01"],
 )
```




## Mix and match

You can mix and match multiple attributes in a find function to have a more granular search.  
The order of the arrays should correspond to the attribute you are filtering on. 

```python
# Find Companies that has a name that contains o and a budget greater than 100 and a founding_date after 04/01/20202
ans = codexkg.find(
     concept="Company",
     concept_attrs=["name", "budget","founding_date"],
     concept_conds=["contains", "greater than","after"],
     concept_values=["o", 100,"2020-04-01"],
    )
```

## Find Concepts with a relation that has attribute conditions

You can also find concepts that have a relation to other concepts with conditions    
Each array corresponds to the rel_actions  

* rel_action is the role the concept plays
* concept_rels is the other Concept
* concept_rel_attrs= is an array of arrays. The array you make should be the attributes for the other concept ([["name", "product_type"]])
* concept_rel_conds= is an array of arrays. The array you make should be the conditions for the other concept ([["equals", "equals"]])
* concept_rel_values= is an array of arrays. The array you make should be the values for the other concept ([["Pixel", "phone"]])


```python
# Find Companies that produce a product that have a name equal to Pixel and a product type that equals phone
ans = codexkg.find(
     concept="Company",
     rel_actions=["produces"],
     concept_rels=["Product"],
     concept_rel_attrs=[["name", "product_type"]],
     concept_rel_conds=[["equals", "equals"]],
     concept_rel_values=[["Pixel", "phone"]],
    )
```

You can also have conditions on the base concept

```python
ans = codexkg.find(
     concept="Company",
     concept_attrs=["name", "budget"],
     concept_conds=["equals", "greater than"],
     concept_values=["Google", 100],
     rel_actions=["produces"],
     concept_rels=["Product"],
     concept_rel_attrs=[["name", "product_type"]],
     concept_rel_conds=[["equals", "equals"]],
     concept_rel_values=[["Pixel", "phone"]],
    )
```



## Find Concepts with a relation and the relation has attributes

You can also query the relation attributes in addition to everything else.  
Each array corresponds to the rel_actions  

* with_rel_attrs = is an array of arrays. The array you make should be the attributes for the other concept ([["note"]])
* with_rel_conds = is an array of arrays. The array you make should be the conditions for the other concept ([["contains"]])
* with_rel_values = is an array of arrays. The array you make should be the values for the other concept ([["pixel"]])


```python
ans = codexkg.find(
     concept="Company",
     concept_attrs=["name", "budget"],
     concept_conds=["equals", "greater than"],
     concept_values=["Google", 100],
     rel_actions=["produces"],
     concept_rels=["Product"],
     concept_rel_attrs=[["name", "product_type"]],
     concept_rel_conds=[["equals", "equals"]],
     concept_rel_values=[["Pixel", "phone"]],
     with_rel_attrs=[["note"]],
     with_rel_conds=[["contains"]],
     with_rel_values=[["pixel"]],
    )

```


## Example output


```
{'Company':         name   budget
0     Google   999.99
1     Amazon  1000.00
2      Apple   123.45
3  Microsoft   500.00}

{'Company':      name  budget
0  Google  999.99,
 'Product':   product_type   name
0        phone  Pixel,
 'Productize': None}


```
