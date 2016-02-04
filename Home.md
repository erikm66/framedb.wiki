Función query
La utilizamos para preparar las querys, le pasamos por parametro la query , con la query hacemos un "$this->stmt = $this->db->prepare($sql);" para prepararla y para utilizarla 
Aquí la metemos en una variable 
$query="SELECT * FROM users WHERE email=:email AND pass=:pass";
y aquí se la pasamos a la función.
$this->query($query);
Función bind
La utilizamos para enlazar parametros a las consultas, por parametro le pasaremos los valores y parametrosy el tipo sera null y en la propia función comprobaremos que tipo de datos es el valor.
La query en cuestion.
$query="SELECT * FROM users WHERE email=:email AND pass=:pass";
Y enlazamos los valores.
$this->bind(':email',$email);
$this->bind(':pass',$password);
Función execute
Ejecutara la query preparada con 
$this->query($query); 
$this->execute();
Función resultSet
Extrae el array de valores de la sentencia que le pasemos 
Función single
Lo utilizaremos cuando sepamos que la sentencia devuelve un único valor.
Función rowCount
Devolvera el numero de filas de un select o el numero de filas afectadas después de un insert, delete o update.
Función lastInsertId
Nos devolvera el último id que se haya insertado en la tabla.
Función beginTransaction, endTransaction y cancelTransaction
Para el control de transacciones para iniciar una transaccion(begin), acabarla(end) o cancelarla(cancel) 

Función debugDumpParams
La utilizaremos para depurar las sentencias preparadas y así ver la sentencia y cada parámetro que le enlazamos
