[current index description -- link to: https://github.com/NCBI-Hackathons/Generating-a-Fungal-Index-for-the-SRA/wiki/Getting-Started#output]

[link to virus discover example]

[define objective: add more fields to index]

Template function

```python
def field_name(id1, id2, length, score, length2, e_value, identities, gaps, strand):
  """ Describe """
  field_value = ...
  return field_value
```