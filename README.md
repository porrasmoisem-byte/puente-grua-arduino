 🏗️ Control de Puente Grúa con Arduino

Sistema de control electromecánico para un puente grúa desarrollado en C++ para microcontroladores Arduino.

📋 Descripción del Proyecto
Este código permite operar un puente grúa a través de comandos enviados por el monitor serial. El sistema controla el desplazamiento horizontal (carro) y el movimiento vertical (gancho) utilizando señales PWM para una gestión precisa de las velocidades de los motores.

 🛠️ Tecnologías y Hardware
* Lenguaje:** C++
* Plataforma:** Arduino IDE
* Actuadores:** Motores de corriente continua (DC)
* Control de Potencia:** Señales PWM (Modulación por Ancho de Pulsos)

# 🎮 Comandos de Operación (Monitor Serial)
El sistema escucha a 9600 baudios y responde a los siguientes caracteres:
* `a` : Mueve el carro hacia la izquierda.
* `d` : Mueve el carro hacia la derecha.
* `w` : Sube el gancho.
* `s` : Baja el gancho.
* `x` o `[Espacio]` : Parada de emergencia (detiene todos los motores).

#⚙️ Estructura del Código
El sistema define pines específicos para puentes H o relés direccionales, permitiendo configurar de manera independiente la velocidad máxima del carro transversal y la velocidad de izaje del gancho para evitar balanceos en la carga.