__Transacciones__

 * __Motivación__. 
  
   Nos inspiramos en el funcionamiento de [Bitcoin](https://bitcoin.org/es/) y sus conceptos, es este caso se busca adaptar el concepto de *Transacción* en el flujo de recetas que son prescriptas por [Prescrypto](https://www.prescrypto.com/) y guardadas en la blockchain [RxChain](https://www.rxchain.pro/).

 * __Definición__.
   
   Una transacción en RxChain es un elemento que contiene una *receta input*, una *receta output* y *readable*, 
   * La receta input nos indica quien fue el dueño anterior a los datos de la receta. 
   * La receta output nos indica quien es el dueño actual de los datos de la receta. 
   * Readable nos indica si podemos o no transferir una receta.
   
     ![codecogseqn 6](https://user-images.githubusercontent.com/28746720/43244245-ad0baeea-906f-11e8-81b1-a1f8bcfa51e7.png) 

     *Composición de una transacción*
   
    Al contener recetas una transacción, entonces se tiene que la relación que existe entre ellos es de muchos a muchos, es decir, una receta puede tener más de una transacción y una transacción puede tener mas de una receta.      

   También puede ocurrir el caso de que una transacción __NO__ contenga una receta input, cuando esto ocurra diremos que tenemos una __transacción inicial__, pero una transacción __SIEMPRE__ debe contener una receta output.
   
   ![codecogseqn 5](https://user-images.githubusercontent.com/28746720/43244306-e23f1836-906f-11e8-9d53-caf42cf81595.png)

   *Composición de una transacción inicial*
   
   Por último readable es un valor booleano y su interpretación es la siguiente:
    
   * Para el usuario dueño de la receta input:
     
     Readable es __False__, ya que no es el último dueño de los datos, por lo cual ya no los puede transferir y no podrá acceder a ellos, pero si aparecerá en el historial de transacciones.
 
    * Para el usuario dueño de la receta output:
      
      Readable es __True__, ya que es el último dueño de los datos, entonces puede acceder a ellos y transferirlos.     
   
   En la tabla siguiente se comparan los conceptos utilizados en RxChain y en Bitcoin, a manera de que si el lector conoce bitcoin pueda asociarlos.
   
     Bitcoin       | RxChain
    :-------------:|:-------------:
    Script input   | Receta input
    Script output  | Receta output
    Spent          | Readable   
   
 * __Comportamiento de las transacciones en los bloques.__
   
   Se tiene que las transacciones están contenidas en bloques y la relación que existen entre ellos es de uno a muchos, es decir, un bloque puede tener muchas transacciones, pero una transacción no puede tener dos bloques.

   Ahora describimos lo que ocurre en RxChain cuando se genera una transacción:

   * Se comprueba que la firma del payload encriptado sea el correcto, con la llave pública de quien realiza la transaación. En caso de ser válida la firma, es valida la transacción, de caso contrario no.
   * Se realiza una *proof of work* mediante el algoritmo [Hashcash](http://blog.prescrypto.com/2018/04/27/recetas-electronicas-y-bitcoin/)<sup>[1](#nota1)</sup>
   * Si el _hashcash_:
      * Es válido, se crea un bloque con todas las transacciones anteriores válidas o no válidas  
      * Es invalido, se queda en espera de una nueva transaccion para volver a intentar el *proof of work*
   
    ![diagrama de flujo rxchain](https://user-images.githubusercontent.com/28746720/43249919-a195ae64-9081-11e8-9ce3-fb47a8e90205.png)

    Diagrama de flujo de una transacción (TX) en RxChain.
 
    <sup name="nota1">1</sup> En nuestro blog explicamos como funciona el *Proof of Work* en Prescrypto.
 
 * __Funcionamiento.__

   Explicaremos en funcionamiento de las transacciones, contando las siguientes historias de usuario, haciendo referencia a una transacción inicial y una transacción respectivamente, para esto tenga presente el diagrama siguiente;
   
   ![codecogseqn](https://user-images.githubusercontent.com/28746720/43244447-4717e058-9070-11e8-955b-5a95b7018362.png)

   *Historial de transacciones de un receta*
   
  1. El paciente Mariano se siente raro y acude con el médico César, este le prescribe un tratamiento con medicamentos; en este caso se tiene que se crea una transacción, entonces ocurre:        
   
      * En Prescrypto 
         * César ingresa a Prescrypto con sus llaves públicas y privadas; 
         * César prescribe la receta y encripta los datos con la llave pública de Mariano;
         * Se firma el *payload* encriptado con la llave privada de Cesar.
      * En RxChain    
         * Se comprueba la firma del *payload* encriptado;
         * Se realiza la *proof of work*.

      __Observación.__  
      Notemos que la receta hecha por César es la receta output en el diagrama y así se genera la transacción inicial Tx<sub>0</sub>.

  2. Jesús esa interesado en la información que contiene la receta de Mariano y el acepta transferir sus receta (puede ser que a cambio Mariano recibe un pago con una criptomoneda); en este caso se tiene que se hace una transacción, entonces ocurre:       
   
      * En Prescrypto 
         * Mariano ingresa a Prescrypto con sus llaves públicas y privadas; 
         * Mariano consulta sus recetas con readable true y la selecciona;
         * Se decriptan los datos de la receta con la llave privada de Mariano: 
         * Se encriptan los datos de la receta con la llave pública de Jesús;
         * Se firma el *payload* encriptado con la llave privada de Mariano.
      * En RxChain    
         * Se comprueba la firma del *payload* encriptado con llave pública de Mariano;
         * Se realiza la *proof of work*.
 
      __Observaciones.__  
      Notemos que la receta de César para Mariano es la receta input y la receta de Mariano para Jesús es la receta output en el diagrama respectivamente, así se genera la transacción Tx<sub>1</sub>.  

      Además la receta de César para Mariano ahora tiene *readable* igual a False, por lo tanto Mariano no puede volverla a transferir y tampoco puede acceder a ella; ya que Jesús ahora es el dueño de la dicha receta.