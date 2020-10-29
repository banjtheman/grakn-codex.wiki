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