One of the documents relating to openWEMI related FRBR and in particular WEMI to Ranganathan’s classification. A recent document suggested that Work might be used to gather documents by user interest such as genre. This might look like:
```
Work = fantasy fiction 
  Expression1 = text 
  Expression2 = computer game 
  Expression3 = graphic novel 
```

```mermaid
flowchart BT
A([Fantasy fiction])
B([text])
C([computer game])
D([graphic novel])
B --expresses --> A
C --expresses --> A
D --expresses--> A

```