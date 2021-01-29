# Descripción de problema.
La aplicación Circuit Designer consiste en un simulador 2D desarrollado en Python con la biblioteca Pygame, donde el usuario tiene a su disposición diferentes componentes para desarrollar un circuito electrónico resistivo con con configuraciones en serie, paralelo o una combinación de ambas configuraciones, entre los componentes se encuentran fuente de poder, resistencia y cableado.

Debido al hecho que el circuito utiliza resistencias, hace uso y aplicación de la ley de Ohm, definida matemáticamente como:
* V = IR

donde V representa la tensión eléctrica o voltaje, I la corriente o amperaje y R la resistencia.

En el proceso de simulación, la aplicación permite al usuario ingresar el voltaje de la fuente de poder, los Ohmios de la resistencia y el nombre de la resistencia, con la opción de verlo reflejado en la simulación, si coloca el cursor encima de uno de los componentes.
Cuando es creado el circuito, la aplicación lo simula mostrando los valores de voltaje, dando paso a la opción de guardar el circuito en un documento de texto y lo mismo al inverso.