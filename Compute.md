# Codex Compute
This page will go into detail about how the compute function works

For detail see Grakn's offical documenation   
https://dev.grakn.ai/docs/query/compute-query#compute-statistics  


```python

actions_list = [
        "Count",
        "Sum",
        "Maximum",
        "Minimum",
        "Mean",
        "Median",
        "Standard Deviation",
    ]



def compute_searches(codexkg):

    # Compute the Sum of Company budget and the Count of Products
    ans = codexkg.compute(
        actions=["Sum", "Count"],
        concepts=["Company", "Product"],
        concept_attrs=["budget", ""],
    )

    logging.info(ans)

    # Compute the Mean of Company budget and the Standard Deviation
    ans = codexkg.compute(
        actions=["Mean", "Standard Deviation"],
        concepts=["Company", "Company"],
        concept_attrs=["budget", "budget"],
    )

    logging.info(ans)


    # Compute the Max of Company budget
    ans = codexkg.compute(
        actions=["Max"],
        concepts=["Company"],
        concept_attrs=["budget"],
    )

    logging.info(ans)


```



## Example output

```python
{'Mean': [{'answer': 655.86,
           'concept': 'Company',
           'query': 'compute mean of budget, in Company;'}],
 'Standard Deviation': [{'answer': 368.9886665603702,
                         'concept': 'Company',
                         'query': 'compute std of budget, in Company;'}]}

```