<p align="center"; size = 5>
  <FONT SIZE=3><b>Base de datos NoSql - Neo4j</b></font>
</p>

Es una base de datos NoSQL esta orientada a grafos ya que almacena información por medio de nodos y aristas.

<p align="center"; size = 5>
  <FONT SIZE=3><b><img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-jecueva1997/blob/main/REA/grafo.png"></b></font>
</p>

## Arquitectura 

### Arquitectura High Available Cluster

<p align="center"; size = 5>
  <FONT SIZE=3><b><img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-jecueva1997/blob/main/REA/HighAvailableCluster.jpg"></b></font>
</p>

Todas las instancias se comunican constantemente con el resto para coordinarse y conocer su estado, las lecturas se pueden hacer sobre cualquier instancia para garantizar la accesibilidad.

Si se realizan escrituras directamente sobre la instancia principal ésta se propaga a un numero determinado de las secundarias, pero si se realiza sobre la instancia secundaria esta se propaga hacia la principal, ya que debe estar correctamente actualizada para tener los mismos datos que la instancia principal.

En caso de que la instancia principal deje de operar. el resto de las demás instancias determinan quien sera la nueva instancia principal   

### Arquitectura Casual Cluster 

<p align="center"; size = 5>
  <FONT SIZE=3><b><img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-jecueva1997/blob/main/REA/Cluster.jpg"></b></font>
</p>

Existen 2 tipos de componentes 

* Core Server: se encarga de salvaguardar los datos, para que de esta manera la escritura de datos se propague aun un Core Server y sea exitosa

* Read replicas: se encarga de escalar la carga de trabajo de las operaciones de lectura ya que el Core Server recibe una capia de los datos

Casual Consistency: determina y garantiza que se hayan efectuado determinadas operaciones de escritura.

### Modelo de datos

* Nodos: representan las entidades con un concepto de identidad único.

* Relaciones: representan las conexiones o interacciones entre los diferentes nodos

* Propiedades: son equivalentes a columnas de las tablas del modelo relacional 

<p align="center"; size = 5>
  <FONT SIZE=3><b><img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-jecueva1997/blob/main/REA/propiedades.jpg"></b></font>
</p>

Etiquetas: se utilizan para agruparlas

### Criterios de diseño

1. Identificar las preguntas del dominio

2. Identificar las entidades y relaciones 

3. Traducir en expresiones Cypher

### Cypher

<p align="center"; size = 5>
  <FONT SIZE=3><b><img src="https://github.com/PlataformasWeb-P-AA2021/consulta1bim-jecueva1997/blob/main/REA/Cypher.jpg"></b></font>
</p>

Es un lenguaje desarrollado por Neo4j para la creación de bases de datos, inserción, modificado, borrado y consulta de los datos

Crear nuevos nodos con  **CREATE**

`CREATE(LaroNodo:persona {nombre: ‘Laro’, anio_nac: 1988})`

Crear relaciones entre nodos **CREATE** y **MATCH**

`CREATE(LaroNodo:persona {nombre: ‘Laro’, anio_nac: 1988})`

`CREATE(ValvanuzNodo:persona {nombre: ‘Valvanuz’, anio_nac: 1993})`

Crear conpropiedades  y nodos de destino **->**

`CREATE (ValvanuzNodo)-[:AMIGO_DE {anio_desde:[2017]}]->(LaroNodo),
(LaroNodo)-[:AMIGO_DE {anio_desde:[2017]}]->(ValvanuzNodo)`

Consultas con el operador **MATCH**

Retorno de resultados

`MATCH (p:persona) RETURN p`

Al no indicar etiqueta esta se guarda en la variable **p**

`MATCH (p) RETURN p`

Indicar las propiedades que se quiere mostrar con el **.**

`MATCH (p:persona) RETURN p.nombre, p.anio_nac`

Uso de condicional **WHERE**

`MATCH (p:persona) WHERE p.nombre=‘Laro’ RETURN p.nombre, p.anio_nac`

Operadores **AND** , **OR**, **XOR** para poder concatenar con el **WHERE**

`MATCH (p:persona) WHERE p.nombre=‘Laro’ OR p.anio_nac>1992 RETURN p`

`MATCH (p:persona) WHERE p.nombre=‘Laro’ AND p.anio_nac>1992 RETURN p`

`MATCH (p:persona) WHERE p.nombre=‘Laro’ XOR p.anio_nac>1992 RETURN p`

Para comparar valores y campos **=**, **<>**, **>**, **<**, **>=**, **<=**

`MATCH (p:persona) WHERE p.anio_nac>=1980 AND p.anio_nac<1991 AND
p.nombre=‘García’ AND p.nombre<>‘Manuel ’RETURN p`

Otros operadores

**IN** retorna valores cuyos estén en medio de un conjunto de valores dados

`MATCH (p:persona) WHERE p.anio_nac IN [1993,1995] RETURN p`

**STARTS/ENDS WITH** comprueba si el string termina o comienza por una secuencia de caracteres

`MATCH (p:persona) WHERE p.nombre STARTS WITH “L” RETURN p`

**CONTAINS** comprueba si el string contiene una cadena concreta de caracteres

`MATCH (p:persona) WHERE p.nombre CONTAINS “ar” RETURN p`

Al igual que en SQL existen los operadores **ORDER BY**, **LIMIT**, **DISTINCT**

`MATCH (p:persona) RETURN p ORDER BY p.nombre ASC, p.anio_nac DESC`

`MATCH (p:persona) RETURN p LIMIT 1`

`MATCH (p:persona) RETURN DISTINCT p`

El lenguaje Cypher ofrece operaciones de agregación como **sum**, **avg**

`MATCH (p:persona) WHERE p.anio_nac>1980 RETURN count(*)`

En el lenguaje Cypher no existe la clausula **GROUP BY** esta es implícitita 

`MATCH (p:persona) WHERE p.anio_nac>1980 RETURN p.genero, count(*)`

Operaciones con **MATCH** similares al **JOIN** en **SQL**

En este ejemplo retorna todas
las relaciones de amistad. En este caso, retornará las dos relaciones creadas
con anterioridad: Valvanuz como amiga de Laro, y Laro como amigo de
Valvanuz (ojo a la dirección de la flecha “->”, que indica el sentido de la
relación que se consulta):

`MATCH relation=(p1:persona)-[r:AMIGO_DE]->(p2:persona) RETURN relation`

Según la anterior consulta retornar las relaciones de amistad del año 1988

`MATCH relation=(p1:persona)-[r:AMIGO_DE]->(p2:persona) WHERE
p1.anio_nac=1988 RETURN relation`

Consulta utilizando las propiedades del **WHERE**

`MATCH relation=(p1:persona)-[r:AMIGO_DE]->(p2:persona) WHERE r.anio_desde
=2017 RETURN relation`

Consulta añadiendo varias distancias en la relación ***1..2**

`MATCH relation=(p1:persona)-[r:AMIGO_DE*1..2]
->(p2:persona) WHERE p1.nombre=‘Laro’ RETURN p2.nombre`

Operador **SET**

Se utiliza para añadir nuevas propiedades a un nodo

`MATCH (p:persona) WHERE p.nombre=‘Laro’
SET p.apellido1 = ‘Ceballos’
RETURN p`

También se utiliza para eliminar propiedades

`MATCH (p:persona) WHERE p.nombre=‘Laro’
SET p.apellido1 = NULL
RETURN p`

Operador **REMOVE**

Se lo puede utilizar al igual que el **SET** para eliminar valores

`MATCH (p:persona) WHERE p.nombre=‘Laro’
REMOVE p.apellido1
RETURN p`

También se lo utiliza para eliminar etiquetas de un nodo

`MATCH (p) WHERE p.nombre=‘Laro’
REMOVE p:persona
RETURN p`

Operador **DELETE**

`MATCH (p:persona) WHERE p.nombre=‘Laro’ DELETE p`

Tomar en consideracióon que para eliminar un nodo. es necesario eliminar todas sus relaciones 

`MATCH relation=(p1:persona)-[r:AMIGO_DE]
->(p2:persona) WHERE p1.nombre=‘Laro’ DELETE r`

Pueden elimarse  en una sola operación el nodo y sus relaciones utilizando el **DETACH**

`MATCH (p:persona) WHERE p.nombre=‘Laro’ DETACH DELETE p`

**CONTRAINS**

** IS UNIQUE** para que los nodos no puedan repetirse

`CREATE CONSTRAINT ON (p:persona) ASSERT p.nif IS UNIQUE`

**EXITS** obliga a que exista en todo los nodos una misma etiqueta 

`CREATE CONSTRAINT ON (p:persona) ASSERT exists (p.nombre)`

**IS NODE KEY** obliga a que una propiedad o un conjunto de estas existan y admeás sean únicas

`CREATE CONSTRAINT ON (p:persona) ASSERT (p.id) IS NODE KEY`

**ÍNDICES**

Existen 2 tipos: simples y compuestos

Simples, es decir que exista una sola propiedad que es parte del indice como por ejemplo la "cédula" de una persona

`CREATE INDEX ON :persona(dni)`

Compuesto, que tenga varias propiedades en el índice

`CREATE INDEX ON :persona(nombre, fecha_nac)`

`
### Conclusiones 

Es un modelo que que funciona a una gran velocidad en la lectura y escritura de datos, pero sin descuidar la protección de éstos.

Es un modelo que si al conocer SQL sería fácil su adaptación a este, ya que posee algunas de las sintaxis y conceptos en este modelo de base de datos no relacionales

































