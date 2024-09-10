openWEMI can be used with metadata vocabularies that describe resources but that do not natively make use of the work, expression, manifestation or item concepts. One such example is schema.org.

schema.org does not organize its metadata vocabulary around the concepts of Work, Expression, Manifestation, Item. It has a class, CreativeWork, and it has other classes, like Product, that could be described, in whole or in part, with openWEMI concepts. openWEMI is not limited to traditional creative works but can be used for any **created** resources. This includes products in general, and other resources that are defined separately in schema.org like vehicles, recipes, and buildings. schema.org also has less specificopenWEMI may be particularly useful where there is a desire or need to bring out the creation aspects like design principles, or relationships between creations that express a single work.

One could analyze the properties of schema:CreativeWork into WEMI, such as:
```
Work aspects:
   schema:author
   schema:temporal
   
Expression aspects:
    schema:text
    schema:translator
    schema:recordedAt
    schema:isBasedOn
    
Manifestation aspects:
    schema:datePublished
    schema:publisher
    schema:provider
    schema:size
    
Item aspects:
    schema:contentLocation
```    
Some subclasses of CreativeWork add type-specific properties where needed (others use only the CreativeWork properties). MusicRecording, which refers to a single recorded "track" could describe a type of work or an expression of a work, depending on the schema:CreativeWork properties used. schema:MusicRecording properties include:
```
Expression
    schema:byArtist
    schema:duration

Manifestation
    schema:inAlbum
    schema:inPlaylist
```
schema:CreativeWork subclasses may add properties that could be used for any one of the openWEMI classes such as the schema:Diet, which defines:
```
Work
    schema:physiologicalBenefits
    schema:endorsers
```    
openWEMI is not limited to the traditional creative resources like literature and arts. schema.org separates some created resources apart from schema:CreativeWork. These resources can also be described with openWEMI concepts. There is a large category in schema.org called "Product". The schema:Product class's properties mainly describe a Manifestation and/or an Item, but does not include the design considerations of a product such as the name of the designer. Presumably properties from other vocabularies could fill in those aspects when needed.
```
Manifestation
    schema:color
    schema:hasMeasurement
    schema:height
Item
    schema:itemCondition
    schema:purchaseDate
 ```   

All of this to say that schema.org is not organized around WEMI principles, but one could use openWEMI to indicate WEMI aspects in a description using schema.org.

