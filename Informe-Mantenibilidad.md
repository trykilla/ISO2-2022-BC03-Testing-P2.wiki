## Estado inicial

Tras importar los plugins y generar los reportes con *mvn build site:site* obtenemos las siguientes imágenes:

### PMD

![image](https://user-images.githubusercontent.com/109770731/208894701-905c62a8-0a9d-4466-ad71-76757669d4da.png)

### FindBugs

![image](https://user-images.githubusercontent.com/109770731/208894892-68ec4643-be12-4be2-99ea-05a4e6c7bff3.png)

Podemos observar, primeramente en el informe de PMD obtenemos un conjunto de "errores" que nos indican que hay paréntesis innecesarios en distintas líneas de los ifs. Para FindBugs obtenemos dos bugs: 
* Nos reporta que en la clase **Main** el scanner debe especificar el *"encoding"*.
* Nos reporta también en la clase **Triángulo** que la excepción debe ser estática.

## Plan de Mantenimiento

Los cambios a realizar son sencillos; bastaría con eliminar los paréntesis innecesarios (si es posible) y corregir ambos bugs añadiendo al scanner el encoding y hacer la clase estática. 

Estudiando los cambios, vemos una buena viabilidad debido a su sencillez y su poco impacto en el código. Algo que hay que tener en cuenta es que no todos los paréntesis se pueden borrar debido a que son necesarios para el correcto funcionamiento del programa.

Todos los cambios planteados por todos los miembros del grupo (no sólo de la pareja) han sido aceptados por el coordinador. 

En un sistema que marcamos con prioridades del 1 al 4 (1: alta prioridad, 4: poca prioridad), para los paréntesis asignamos una prioridad de 4 debido a que no tiene un gran impacto en el código. Para la resolución de bugs, asignamos un 1 para el cambio en el scanner y un 2/3 para el cambio de la clase a estática.

Las asignaciones de las tareas se han hecho en los correspondientes *issues* (IMPORTANTE: Se debe tener en cuenta que nuestra pareja, Héctor y Rubén, ha trabajado junta en un mismo dispositivo debido a la facilidad que esto nos suponía, por tanto los *issues* serán abiertos pero serán cerrados con un solo commit por parte del coordinador de la pareja (Héctor)).

Las correcciones han sido posibles gracias a la distinta documentación que nos han facilitado tanto PMD como FindBugs.

## Informe de ejecución

Para ejecutar este plan, con finalización a día 21/12/2022, primero se han generado los distintos reports. Tras esto, se han asignado las distintas tareas, para la parte de bugs, Rubén se encargará de ello. Para la parte de eliminar los paréntesis, se encargará Héctor.

En cuanto a los resultados obtenidos:

### PMD

![image](https://user-images.githubusercontent.com/109770731/208897857-ff8c234b-37ff-4e42-95b4-971dd9e3d415.png)

### FindBugs

![image](https://user-images.githubusercontent.com/109770731/208897931-6fd5d0a3-6932-41d9-84f7-5016cb763580.png)

Como vemos, ha habido dos paréntesis que sí que tienen utilidad y no son susceptibles de ser borrados. Por lo demás, todas las líneas han sido corregidas.

Por otra parte, todos los bugs han sido solucionados de forma correcta.




