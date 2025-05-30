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

**Por otro lado, nuestras condiciones de operación, fueron:**

Compatibilidad del entorno: El programa fue ejecutado en una Raspberry Pi con sistema operativo compatible con Python 3 y la biblioteca Pygame, se verificó que los módulos de audio y gráficos funcionaran correctamente, garantizando la estabilidad del entorno de desarrollo.

Organización y acceso a recursos: Las imágenes y sonidos se organizaron dentro de una carpeta específica denominada "assets", y el programa accede a ellos mediante rutas relativas, esta estructura permitió una ejecución limpia y sin errores de carga, siempre que los recursos estén correctamente ubicados.

Requisitos de interacción del usuario: El usuario debe controlar a Meowth usando el mouse y se espera que se realicen clics precisos para golpear al personaje objetivo, en caso de no lograr el golpe, el sistema proporciona retroalimentación inmediata con un sonido de fallo.


## Análisis del código:

```python

import os, pygame
from pygame.locals import *
from pygame import mixer

```
Se importan los módulos necesarios:

* os para gestionar rutas y archivos.

* pygame para gráficos y eventos.

* mixer para cargar y reproducir sonidos.

* pygame.locals importa constantes como QUIT, KEYDOWN, etc.

***

```python

pygame.mixer.init()
if not pygame.font: print('Warning, fonts disabled')
if not pygame.mixer: print('Warning, sound disabled')


```
Inicializa el sistema de audio (mixer) y emite advertencias si los sistemas de fuentes o audio no están disponibles.
***

```python

pygame.mixer.init()
if not pygame.font: print('Warning, fonts disabled')
if not pygame.mixer: print('Warning, sound disabled')


```
Inicializa el sistema de audio (mixer) y emite advertencias si los sistemas de fuentes o audio no están disponibles.
***

```python

main_dir = os.path.split(os.path.abspath(__file__))[0]
data_dir = os.path.join(main_dir, 'assets')

```
Se determina la carpeta base donde está el archivo Python y se crea la ruta hacia la carpeta assets, donde se almacenan las imágenes y sonidos usados por el juego.
***


```python

def load_image(name, colorkey=None):
    fullname = os.path.join(data_dir, name)
    try:
        image = pygame.image.load(fullname)
    except pygame.error as e:
        print('Cannot load image:', fullname)
        raise SystemExit(str(e))
    image = image.convert()
    if colorkey is not None:
        if colorkey == -1:
            colorkey = image.get_at((0, 0))
        image.set_colorkey(colorkey, RLEACCEL)
    return image, image.get_rect()


```
Función para cargar una imagen desde la carpeta assets, Si se especifica colorkey, se hace transparente ese color (útil para sprites sin fondo). Devuelve la imagen y su rectángulo (rect) para posicionamiento.

***
```python

class Meowth(pygame.sprite.Sprite):
    def __init__(self):
        pygame.sprite.Sprite.__init__(self)
        original_image, self.rect = load_image('meowth.png', -1)

        new_width = int(original_image.get_width() * 0.3)
        new_height = int(original_image.get_height() * 0.3)
        self.image = pygame.transform.scale(original_image, (new_width, new_height))

        self.rect = self.image.get_rect()
        self.punching = 0

```
Clase que representa al personaje Meowth, controlado por el jugador, se carga la imagen, se escala al 30% y se inicializa su estado (punching = 0).
***

```python

    def update(self):
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(5, 10)


```
Actualiza la posición de Meowth para que siga al cursor, si está en modo de golpeo (punching), se desplaza un poco para simular movimiento.
***

```python

    def punch(self, target):
        if not self.punching:
            self.punching = 1
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)

```
Detecta si Meowth golpea a otro sprite (target) usando una caja de colisión reducida (inflate), retorna True si hay colisión.
***

```python

    def unpunch(self):
        self.punching = 0


```
Desactiva el estado de golpeo.
***

```python
class Pikachu(pygame.sprite.Sprite):
    def __init__(self):
        pygame.sprite.Sprite.__init__(self)
        self.image, self.rect = load_image('pikachu.png', -1)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        self.movex = 6
        self.movey = 5
        self.dizzy = 0



```
Clase que representa al personaje Pikachu, que se mueve automáticamente, se carga su imagen, se define su área de movimiento y se inicializa su velocidad y estado (dizzy = 0 para no aturdido).
***

```python

    def update(self):
        if self.dizzy:
            self._spin()
        else:
            self._move()

```
Actualiza a Pikachu: si está aturdido gira sobre sí mismo, si no, se mueve.

***

```python

    def _move(self):
        newpos = self.rect.move((self.movex, self.movey))
        if newpos.left < self.area.left or newpos.right > self.area.right:
            self.movex = -self.movex
            self.image = pygame.transform.flip(self.image, True, False)
        if newpos.top < self.area.top or newpos.bottom > self.area.bottom:
            self.movey = -self.movey
        self.rect = self.rect.move((self.movex, self.movey))

```
Hace que Pikachu rebote dentro de los límites de la pantalla y cuando toca un borde, invierte su dirección. Si choca con los bordes laterales, también se voltea horizontalmente.
***
```python

    def _spin(self):
        center = self.rect.center
        self.dizzy += 12
        if self.dizzy >= 360:
            self.dizzy = 0
            self.image = self.original
        else:
            self.image = pygame.transform.rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)


```
Cuando está aturdido, gira su imagen en incrementos de 12 grados hasta completar una vuelta completa (360°), luego vuelve a la normalidad.

***

```python
    def punched(self):
        if not self.dizzy:
            self.dizzy = 1
            self.original = self.image


```
Activa el estado de aturdimiento si no lo estaba. Guarda la imagen original para restaurarla después.

***

```python
def main():
    pygame.init()
    screen = pygame.display.set_mode((800, 600))
    pygame.display.set_caption('Meowth vs Pikachu')
    pygame.mouse.set_visible(0)

```
Inicializa Pygame, crea la ventana del juego (800x600) y oculta el cursor.

***

```python
    background = pygame.Surface(screen.get_size())
    background = background.convert()
    background.fill((255, 255, 153))

    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("¡Meowth ataca a Pikachu!", 1, (0, 0, 0))
        textpos = text.get_rect(centerx=background.get_width() // 2)
        background.blit(text, textpos)


```
Crea el fondo amarillo y muestra un texto en la parte superior para ambientar el juego.

***

```python
    screen.blit(background, (0, 0))
    pygame.display.flip()



```
Dibuja el fondo en pantalla y actualiza la visualización.

***

```python
    clock = pygame.time.Clock()
    scratch_sound = pygame.mixer.Sound(os.path.join(data_dir, 'scratch_pcm.wav'))
    pika_sound = pygame.mixer.Sound(os.path.join(data_dir, 'pika_pcm.wav'))

```
Se configura el reloj para limitar los FPS y se cargan los efectos de sonido.

***

```python
    going = True
    while going:
        clock.tick(60)
        for event in pygame.event.get():
            if event.type == QUIT or (event.type == KEYDOWN and event.key == K_ESCAPE):
                going = False
            elif event.type == MOUSEBUTTONDOWN:
                if meowth.punch(pikachu):
                    pika_sound.play()
                    pikachu.punched()
                else:
                    scratch_sound.play()
            elif event.type == MOUSEBUTTONUP:
                meowth.unpunch()

```
Bucle principal del juego:

* Procesa los eventos como cerrar la ventana o presionar escape.

* Detecta clics: si Meowth golpea a Pikachu, suena y se aturde; si falla, suena el rasguño.
***

```python
        allsprites.update()
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

```
Actualiza todos los sprites, redibuja el fondo y los personajes en la pantalla.

***

```python
    pygame.quit()

```
Sale correctamente del juego.

***

```python
if __name__ == '__main__':
    main()

```
Hace que la función main() solo se ejecute si el archivo se ejecuta directamente.

***

## Resultados:

Resultado esperado:

Al ejecutar el programa con el comando python main.py en la Raspberry Pi, se espera que se despliegue una ventana gráfica de 800x600 píxeles con un fondo amarillo y un mensaje en la parte superior que diga “¡Meowth ataca a Pikachu!”, se deben visualizar dos personajes animados: Meowth, que sigue al cursor del mouse, y Pikachu, que se mueve automáticamente por la pantalla, al hacer clic con el mouse, Meowth intenta golpear a Pikachu, si el golpe es exitoso, se debe reproducir un sonido y Pikachu debe girar simulando estar aturdido; si el golpe falla, se debe reproducir un sonido diferente.

Resultado obtenido:

Durante la ejecución del programa, la ventana gráfica se abrió correctamente en la Raspberry Pi, mostrando el fondo amarillo y el mensaje esperado, ambos personajes se visualizaron y animaron correctamente: Meowth siguió el movimiento del cursor y Pikachu se desplazó por la pantalla y al hacer clic, se reprodujeron los sonidos según el resultado del golpe (acertado o fallido), y Pikachu giró cuando era impactado, la detección de colisiones funcionó correctamente, así como la lógica de ataque.

Errores detectados y calibración:

Durante el desarrollo se detectó un problema al cargar las imágenes de los personajes, inicialmente, los archivos estaban en un formato no compatible , lo que provocaba errores de carga en la función load_image() y para solucionarlo, se reemplazaron los archivos por imágenes en formato .png con fondo transparente y se ajustaron correctamente los nombres en el código (meowth.png y pikachu.png). Esto permitió que las imágenes se cargaran sin errores y conservaran transparencia, mejorando la apariencia visual del juego.

[Link de video prueba:](https://youtu.be/Ad5OR_iliVs)

## Conclusión:

La implementación de este proyecto permitió poner en práctica el desarrollo de una aplicación interactiva utilizando la biblioteca Pygame, ejecutada satisfactoriamente en una Raspberry Pi, se logró integrar gráficos, animaciones y sonidos en un entorno de juego sencillo, en el que dos personajes interactúan en tiempo real con el usuario mediante el uso del mouse, además, se evidenció la correcta gestión de recursos externos como imágenes y sonidos, así como la implementación de detección de colisiones y reacciones visuales.