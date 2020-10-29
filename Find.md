# Codex Find

This page will go into detail on how the Find function works. Find is how you can construct queries to get answers without having to write long and completed graql statements. Find has different conditions based on the attribute type you are filtering on as well.

## Find All of a concept

To get all data of a concept, simply pass in the concept. 
```
# Find all companies
ans = codexkg.find("Company")

logging.info(ans)
```




