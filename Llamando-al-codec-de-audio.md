## Descripción:

Para esta actividad, se desarrolló un programa en Python utilizando la biblioteca Pygame, el cual implementa una animación interactiva que simula un pequeño juego ejecutado en una Raspberry Pi, la animación se despliega en una ventana de 800x600 píxeles, donde un personaje animado (Pikachu) se desplaza automáticamente por toda el área de juego, mientras el usuario interactúa mediante el mouse, controlando un segundo personaje (Meowth) que intenta golpearlo.

![image](https://github.com/user-attachments/assets/03138ceb-52a8-4e1d-a028-d21eb0866bde)

## Herramientas utilizadas:

* Raspberry Pi
* Pygame
* Editor de código (VS Code)

## Metodología:
**Para llevar a cabo la práctica, se desarrolló un juego interactivo utilizando la biblioteca Pygame para ser ejecutado en una Raspberry Pi. El procedimiento seguido fue el siguiente:**

Diseño de la animación interactiva: Se definió una ventana de juego con dimensiones de 800x600 píxeles, en la cual dos personajes (Pikachu y Meowth) interactúan entre sí y Pikachu se desplaza automáticamente por la pantalla, rebotando en los bordes, mientras que Meowth es controlado por el usuario mediante el mouse, el objetivo del juego es golpear a Pikachu con Meowth.

Carga de recursos gráficos y sonoros: Se creó una carpeta denominada "assets", donde se almacenaron las imágenes en formato .png de ambos personajes, así como dos archivos de sonido en formato .wav. Se programó una función para cargar y escalar las imágenes, permitiendo trabajar con transparencia y adecuar su tamaño, demás, se inicializó el módulo pygame.mixer para la gestión de efectos sonoros al momento de los impactos.

Desarrollo de la lógica funcional: Se implementaron dos clases principales heredadas de pygame.sprite.Sprite: una para Meowth y otra para Pikachu. Meowth sigue la posición del mouse y ejecuta un movimiento de golpe cuando el usuario hace clic y Pikachu, por su parte, se mueve de forma autónoma y cambia de dirección al colisionar con los bordes de la ventana, si es golpeado correctamente, se activa un efecto de giro simulando desorientación.

Gestión de eventos e interacción: En el ciclo principal del programa, se gestionaron los eventos del mouse y teclado, al presionar el botón del mouse, se comprueba si Meowth colisiona con Pikachu. si el golpe es exitoso, se reproduce un sonido y se activa la animación de Pikachu golpeado; en caso contrario, se reproduce un sonido diferente que simula un fallo.

Ejecución en entorno real: El programa fue ejecutado desde la terminal de la Raspberry Pi mediante el comando python juego.py, lo cual permitió comprobar la interacción en tiempo real, así como la correcta visualización de los personajes y reproducción de sonidos en un entorno físico con mouse y pantalla conectados.

Por otro lado, nuestras condiciones de operación, fueron:

Compatibilidad del entorno: El programa fue ejecutado en una Raspberry Pi con sistema operativo compatible con Python 3 y la biblioteca Pygame. Se verificó que los módulos de audio y gráficos funcionaran correctamente, garantizando la estabilidad del entorno de desarrollo.

Organización y acceso a recursos: Las imágenes y sonidos se organizaron dentro de una carpeta específica denominada "assets", y el programa accede a ellos mediante rutas relativas. Esta estructura permitió una ejecución limpia y sin errores de carga, siempre que los recursos estén correctamente ubicados.

Requisitos de interacción del usuario: El usuario debe controlar a Meowth usando el mouse. Se espera que se realicen clics precisos para golpear al personaje objetivo. En caso de no lograr el golpe, el sistema proporciona retroalimentación inmediata con un sonido de fallo. El juego no requiere entrada de texto, haciendo que la experiencia sea accesible y fluida.