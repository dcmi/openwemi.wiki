
## I want to use openWEMI but I already have a vocabulary and don't want to revise it
openWEMI classes and properties can be used directly in instance data when it is desirable to bring the WEMI concepts into existing metadata. For example, in metadata using schema.org to describe a book, one can add openWEMI class `openwemi:Manifestation` to express that the metadata defines a physical, realized creation.
```
:Abook
    a schema:Book ;
    a openwemi:Manifestation .
```

1.     I'm developing a new vocabulary, how can I use openWEMI?
1.     I'm developing a vocabulary but I don't need all of openWEMI.
1.     I'm developing a vocabulary and I have two kinds of expression.
1.     I have library-provided data and some community data and want to share or link.