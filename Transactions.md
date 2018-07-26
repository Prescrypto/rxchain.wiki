__Transacciones__

 * __Motivación__. 
  
   Nos inspiramos en el funcionamiento de [Bitcoin](https://bitcoin.org/es/) y sus conceptos, es este caso se busca adaptar el concepto de *Transacción* en el flujo de recetas que son prescriptas por [Prescrypto](https://www.prescrypto.com/) y guardadas en la blockchain [RxChain](https://www.rxchain.pro/).

 * __Definición__.
   
   Una transacción en RxChain es un elemento que contiene una *receta input*, una *receta output* y *readable*, 
   * La receta input nos indica quien fue el dueño anterior a los datos de la receta. 
   * La receta output nos indica quien es el dueño actual de los datos de la receta. 
   * Readable nos indica si podemos o no transferir una receta.
   

     <img src="https://user-images.githubusercontent.com/28746720/43233737-2d5e6836-903d-11e8-85bc-ffec97ea0058.png"> 

     *Composición de una transacción*
   
    Al contener recetas una transacción, entonces se tiene que la relación que existe entre ellos es de muchos a muchos, es decir, una receta puede tener más dos transacciones y una transacción puede tener mas de dos recetas.    
   
   Además se tiene que las transacciones están contenidas en bloques y la relación que se tiene entre ellos es de uno a muchos, es decir, un bloque puede tener muchas transacciones, pero una transacción no puede tener dos bloques.   

   También puede ocurrir el caso de que una transacción __NO__ contenga una receta input, cuando esto ocurra diremos que tenemos una __transacción inicial__, pero una transacción __SIEMPRE__ debe contener una receta output.
   
   ![codecogseqn 1](https://user-images.githubusercontent.com/28746720/43234017-17df9000-903f-11e8-9b89-2a18b76b811c.png)

   *Composición de una transacción inicial*
   

   Por último readable es un valor booleano y su interpretación es la siguiente:
    
   * Para el usuario dueño de la receta input:
     
     Readable es __False__, ya que no es el último dueño de los datos, por lo cual ya no los puede transferir y no podrá acceder a ellos, pero si aparecerá en el historial de transacciones.
 
    * Para el usuario dueño de la receta output:
      
      Readable es __True__, ya que es el último dueño de los datos, entonces puede acceder a ellos y transferirlos.     
   
   En la tabla siguiente se comparan los conceptos utilizados en RxChain y en Bitcoin, a manera de que si el lector conoce bitcoin pueda asociarlos.
   
     Bitcoin       | RxChain
    :------------:|:-------------:
    Script input  | Receta input
    Script output | Receta output
    Spent         | Readable
   
 * Funcionamiento.

   ![codecogseqn](https://user-images.githubusercontent.com/28746720/43234034-409bf84e-903f-11e8-8499-dd661c49f119.png)

   *Historial de transacciones de un receta*
 
