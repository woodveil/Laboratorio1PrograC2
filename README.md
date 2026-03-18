 Situación problemática
En el entorno cotidiano, muchas personas buscan mantener hábitos saludables como beber suficiente agua al día.
Sin embargo, llevar un control manual del consumo resulta poco práctico: se tiende a olvidar los registros,
no se tiene claridad sobre cuánto se ha consumido, y no existe retroalimentación inmediata que motive a alcanzar la meta diaria. 
Esta falta de control puede provocar que las personas no cumplan con la cantidad recomendada de hidratación, afectando su bienestar.

 Sectores a los que va dirigida la solución
Sector educativo: estudiantes que desean aprender y practicar hábitos saludables.

Sector laboral: trabajadores que pasan largas jornadas frente a un escritorio y necesitan recordar hidratarse.

Sector personal/salud: cualquier persona interesada en mejorar su calidad de vida mediante el control de su consumo de agua.

 Funciones del programa que resuelven el problema
La aplicación web desarrollada con Vue.js ofrece las siguientes funciones:

Registro de consumos: permite ingresar fácilmente la cantidad de agua bebida en cada momento.

Cálculo automático: muestra el total consumido, el mínimo y máximo registrado, y el porcentaje de la meta diaria alcanzada.

Retroalimentación motivadora: despliega un mensaje visual cuando se cumple la meta, reforzando el hábito.

Interfaz estética y clara: con colores suaves y diseño amigable que facilita la interacción y motiva al usuario.

Preguntas:
1. Explique con sus propias palabras qué es Vue.js y cuál es su función dentro de la página web desarrollada.  
Vue.js es un framework progresivo de JavaScript que permite crear interfaces dinámicas y reactivas. Su función dentro de la página web es manejar la lógica y actualizar automáticamente la interfaz cuando cambian los datos, evitando manipular el DOM de forma manual.

2. Describa qué variables reactivas utilizó en su aplicación y cuál es la función de cada una dentro del sistema.

cantidad: almacena el valor que el usuario ingresa en el campo de texto.

registros: guarda la lista de consumos registrados.

total: acumula la suma de todos los consumos.

meta: define la meta diaria de agua a consumir.

minimo y maximo (computed): calculan el menor y mayor consumo registrado.

porcentajeMeta (computed): calcula el porcentaje de la meta alcanzada.

3. Explique la diferencia entre las siguientes directivas utilizadas en su proyecto: v-bind y v-model.

v-bind: enlaza atributos HTML con valores dinámicos de Vue, por ejemplo v-bind:src="imagenUrl".

v-model: crea un enlace bidireccional entre un input y una variable reactiva, por ejemplo v-model="cantidad".

4. Mencione al menos un ejemplo de evento utilizado dentro de su aplicación.  
Se utilizó el evento @submit.prevent="agregarConsumo" en el formulario, para capturar el envío y ejecutar la función sin recargar la página.

5. Explique para qué utilizó la directiva v-for dentro de su aplicación.  
Se utilizó para recorrer el arreglo registros y mostrar cada consumo en la lista:

html
<li v-for="(registro, index) in registros" :key="index">{{ registro }} ml</li>

6. Describa en qué situación utilizó v-if y qué problema resuelve dentro de su interfaz.  
Se utilizó para mostrar mensajes condicionales, por ejemplo:

html
<p v-if="total === 0">Aún no has registrado consumo.</p>
Esto resuelve el problema de mostrar información solo cuando es relevante.

7. Explique cómo se realiza la validación de datos en su aplicación y por qué es importante validar la información ingresada por el usuario.  
La validación se realiza en la función agregarConsumo, verificando que la cantidad ingresada sea mayor a 0:

js
if (!cantidad.value || cantidad.value <= 0) {
  alert('Ingresa una cantidad válida')
  return
}
Es importante validar para evitar registros vacíos o incorrectos y asegurar que los cálculos sean precisos.
