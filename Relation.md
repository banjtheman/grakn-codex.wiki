# Codex Relations

A relation describes how two or more things are in some way connected to each other. For example, `friendship` and `employment`. Each of these relations must relate to roles that are played by something else in the domain. In other words, relations are dependent on the existence of at least two other things

Codex makes it very easy to create relations by importing data from a CSV.   

## Importing entities

In order to have a relationship, we need at least one entity. For this example, we will use The company and product entities, to make a Productize relationship.  
**Note: These are completely made up values and are for demonstration purposes only**

Company CSV
```
name,budget,next_product_date
Apple,123.45,2020-04-02
Google,999.99,2018-09-02T10:32:11.09
Microsoft,500.00,2017-10-03
Amazon,1000.00,2020-09-02
```

Product CSV
```
name,product_type
iPhone,phone
Pixel,phone
AWS,cloud
Azure,cloud
Zune,mp3
Microsoft Powerpoint,office
Google Slides,office
```

Productize CSV
```
produced,produces,note
iPhone,Apple,"the 12th one"
Pixel,Google,"pixel xl3"
AWS,Amazon,"started the cloud"
Azure,Microsoft,"to the cloud"
Zune,Microsoft,"1 customer"
Microsoft Powerpoint,Microsoft,"Lots of customers"
Google Slides,Google,"wont be killed yet..."
```

With the help of panadas, we can easily load data into Grakn, and Codex will automatically figure out what data type your column is.

For relationships, the first two columns in the CSV must match the corresponding entities. In this example it is produced and produces, so we use Product and then Company.

```
import pandas as pd
from codex import CodexKg

# Init Codex 
codexkg = CodexKg()

# Connect to keyspace
codexkg.create_db("tech_example")

# load data from csv
tech_companies = pd.read_csv("sample_data/tech_companies.csv")
tech_products = pd.read_csv("sample_data/tech_products.csv")
company_products = pd.read_csv("sample_data/tech_products_rel.csv")

# create entites
codexkg.create_entity(tech_companies, "Company", "name")


# create rels
codexkg.create_relationship(company_products, "Productize", "Product", "Company")


```


You can verify the data was entered by doing a find all query

```
# Find all companies
ans = codexkg.find("Company")
print(ans)
```




 

