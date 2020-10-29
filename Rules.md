# Codex Rules

Rules allow you to check for relationships on concepts based on conditions. In Grakn creating rule is a non trivial task due to lots of the graql required to embed it in your knowledge graph, You can view the full details here https://dev.grakn.ai/docs/schema/rules  

With Codex all you need is to make two conditions using the same format as a find query, and a rule name. Once you create a rule its simple to search for any concepts that match, and get an explanation of why the rule matched.

## Rule Example

```python

def make_tech_rule(codexkg):

    # Find Company that has a name equal to Google
    cond1 = codexkg.rule_condition(
        concept="Company",
        concept_attrs=["name"],
        concept_conds=["equals"],
        concept_values=["Google"],
    )

    # Find Products that has a name that contains Google
    cond2 = codexkg.rule_condition(
        concept="Product",
        concept_attrs=["name"],
        concept_conds=["contains"],
        concept_values=["Google"],
    )

    rule_name = "Google_Product"

    codexkg.make_rule(cond1, cond2, rule_name)

    ans = codexkg.search_rule("Google_Product")
    logging.info(ans)

```


## Congruent Rule

With codex you can create a congruent rule meaning if two concepts have the same attribute then they have relationship X. The concept_conds must be congruent for both conditions and have a concept_value of "". You can add other conditions as well, but congruent must be in same order

```python
def date_rule(codexkg):

    # If Game A has the same release date
    cond1 = codexkg.rule_condition(
        concept="Game",
        concept_attrs=["date"],
        concept_conds=["congruent"],
        concept_values=[""],
    )

    # If Game B has the same release date
    cond2 = codexkg.rule_condition(
        concept="Game",
        concept_attrs=["date"],
        concept_conds=["congruent"],
        concept_values=[""],
    )

    # Rule Name
    rule_name = "same_day_release"

    # Create new rule in Grakn
    codexkg.make_rule(cond1, cond2, rule_name)

    # Get results
    ans = codexkg.search_rule("same_day_release")
    logging.info(ans)

```



