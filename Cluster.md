# Codex Cluster
This page will go into detail about how the cluster queries work. For details about the queries check out Grakn's official documentation

Centrality   
https://dev.grakn.ai/docs/query/compute-query#find-the-most-interesting-instances  

Cluster  
https://dev.grakn.ai/docs/query/compute-query#identify-clusters  

Here are all the clusteer actions you can use

```python
def cluster_searches(codexkg):

    # Find centrality cluster by degree
    ans = codexkg.cluster(
        cluster_action="centrality", action="degree", cluster_type="All"
    )

    logging.info(ans)

    # Find centrality cluster by degree using the Product, Company and Productize concepts
    ans = codexkg.cluster(
        cluster_action="centrality",
        action="degree",
        cluster_type="Subgraph",
        cluster_concepts=["Product", "Company", "Productize"],
    )

    logging.info(ans)

    # Find centrality cluster by degree using the Product, Company and Productize concepts with given type of Company
    ans = codexkg.cluster(
        cluster_action="centrality",
        action="degree",
        cluster_type="Subgraph",
        cluster_concepts=["Product", "Company", "Productize"],
        given_type="Company",
    )

    logging.info(ans)

    # Find centrality cluster by k-core with a k-min of 2
    ans = codexkg.cluster(cluster_action="centrality ", action="k-core", k_min=2)

    logging.info(ans)

    # Find a cluster by k-core with a k-min of 2 using the Product, Company and Productize concepts
    ans = codexkg.cluster(
        cluster_action="cluster",
        action="k-core",
        cluster_concepts=["Product", "Company", "Productize"],
        k_min=2,
    )

    logging.info(ans)

    # Find a connected component cluster using the Product, Company and Productize concepts
    ans = codexkg.cluster(
        cluster_action="cluster",
        action="connected",
        cluster_concepts=["Product", "Company", "Productize"],
    )

    logging.info(ans)


```



### Example output


```python
{'answers': {'clusters': [1, 2, 3, 4],
             'ent_map': {'Company': {'data': {1: [{'budget': 500.0,
                                                   'name': 'Microsoft'}],
                                              2: [{'budget': 1000.0,
                                                   'name': 'Amazon'}],
                                              3: [{'budget': 123.45,
                                                   'name': 'Apple'}],
                                              4: [{'budget': 999.99,
                                                   'name': 'Google'}]}},
                         'Product': {'data': {1: [{'name': 'Azure',
                                                   'product_type': 'cloud'},
                                                  {'name': 'Zune',
                                                   'product_type': 'mp3'},
                                                  {'name': 'Microsoft '
                                                           'Powerpoint',
                                                   'product_type': 'office'}],
                                              2: [{'name': 'AWS',
                                                   'product_type': 'cloud'}],
                                              3: [{'name': 'iPhone',
                                                   'product_type': 'phone'}],
                                              4: [{'name': 'Google Slides',
                                                   'product_type': 'office'},
                                                  {'name': 'Pixel',
                                                   'product_type': 'phone'}]}},
                         'Productize': {'data': {1: [{'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"Zune", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Microsoft", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': '1 customer',
                                                      'produced': 'Zune',
                                                      'produces': 'Microsoft'},
                                                     {'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"Azure", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Microsoft", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': 'to the cloud',
                                                      'produced': 'Azure',
                                                      'produces': 'Microsoft'},
                                                     {'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"Microsoft '
                                                                       'Powerpoint", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Microsoft", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': 'Lots of '
                                                              'customers',
                                                      'produced': 'Microsoft '
                                                                  'Powerpoint',
                                                      'produces': 'Microsoft'}],
                                                 2: [{'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"AWS", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Amazon", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': 'started the '
                                                              'cloud',
                                                      'produced': 'AWS',
                                                      'produces': 'Amazon'}],
                                                 3: [{'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"iPhone", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Apple", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': 'the 12th one',
                                                      'produced': 'iPhone',
                                                      'produces': 'Apple'}],
                                                 4: [{'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"Google '
                                                                       'Slides", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Google", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': 'wont be killed '
                                                              'yet_dot__dot__dot_',
                                                      'produced': 'Google '
                                                                  'Slides',
                                                      'produces': 'Google'},
                                                     {'codex_details': '{"rel1_key": '
                                                                       '"name", '
                                                                       '"rel1_value": '
                                                                       '"Pixel", '
                                                                       '"rel1_role": '
                                                                       '"produced", '
                                                                       '"rel2_key": '
                                                                       '"name", '
                                                                       '"rel2_value": '
                                                                       '"Google", '
                                                                       '"rel2_role": '
                                                                       '"produces"}',
                                                      'note': 'pixel xl3',
                                                      'produced': 'Pixel',
                                                      'produces': 'Google'}]}}}}}

```
