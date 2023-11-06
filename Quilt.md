![wemiQuilt](https://user-images.githubusercontent.com/1564129/235373824-8e9542fd-1c24-4149-b4fb-83385d26592d.jpg)

In this example, the basic design is the work (and perhaps the work and the expression combined in the black and white drawing); the color design is a manifestation; the actual quilt is the item.

In this case it is hard to separate the work from the expression. However, you could treat the work as very abstract, with a title and a creator, which is consistent with how work is defined. Then drawing of the design would be the expression. What strikes me is that where Work is very important for things like books/stories it is much harder to define them for visual and manufactured items. We don't have a good vocabulary for things that don't use a vocabulary. However, we do have a creator and in essence the Work, as something created, can be represented primarily by the creator of that creation, and maybe a title or a description. 
```
quilt1 a quiltWork ;
dct:title "Big EZ Quilt Pattern" ;
dct:creator <https://www.connectingthreads.com/search?q=Vicki%20Bellino> .

quilt2 a quiltExpression ;
q:qexpresses quilt1 ;
q:quiltDesign <ccc.pdf> .

quilt3 a quiltManifestation ;
q:qmanifests quilt2 ;
q:quiltPattern <ddd.pdf> .

quilt4 a quiltItem ;
q:instantiates quilt3 ;
dct:creator "Karen Coyle" ;
schema:image <http://kcoyle.net/quilts/bigpattern.jpg>
dct:date "2022" .
```