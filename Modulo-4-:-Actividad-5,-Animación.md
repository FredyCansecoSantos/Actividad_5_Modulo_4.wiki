### Objetivo de la actividad

el objetivo es crear un juego para que mediante la raspberry se pueda jugar en una animación de 800x600 pixeles, donde el objeto a animar se desplaza a lo largo y ancho de la pantalla de juego. Se deberá cambiar el objeto de animación, es decir, no usar la imagen chimp y sustituirla por otra de 54x79 pixeles. Además debe cambiar los efectos sonoros del juego. Deberá agregar un icono en el escritorio para su acceso usando un script.

## Descripción del código
Se comienza por construir las clases que constituirán a los objetos de nuestro juego, en este caso definimos a dos, lo cuales serán un fantasma tomado del videojuego de Pac-man y a Pac-man, también dentro de cada clase creada definimos cada una de las acciones que nuestros objetos realizarán, para el caso de Pac-man fue programado para seguir la misma dirección del puntero del ratón, y en dado caso de dar un click con el mouse justo encima del fantasma emitirá un sonido de golpe, además de que este hará girar al fantasma. Para el caso del fantasma se programa de una manera en la que se moverá siguiendo un patrón un poco difícil de decifrar para que precisamente no podamos comerlo con Pac-man, este fantasma al ser comido por Pac-man emitirá un sonido. Posteriormente en nuestro main se incializarán todas las variables necesarias y se procede a crear el fondo.

```c
#Import Modules
import os, pygame
from pygame.locals import *
import random
#from pygame.compat import geterror

from pygame import mixer

pygame.mixer.init()
if not pygame.font: print ('Warning, fonts disabled')
if not pygame.mixer: print ('Warning, sound disabled')

main_dir = os.path.split(os.path.abspath(__file__))[0]
data_dir = os.path.join(main_dir, 'C:/Users/HYUNDAI/Downloads/chimp/')


#functions to create our resources
def load_image(name, colorkey=None):
    fullname = os.path.join(data_dir, name)
    try:
        image = pygame.image.load(fullname)
    except pygame.error:
        print ('Cannot load image:', fullname)
        raise SystemExit(str(geterror()))
    image = image.convert()
    if colorkey is not None:
        if colorkey is -1:
            colorkey = image.get_at((0,0))
        image.set_colorkey(colorkey, RLEACCEL)
    return image, image.get_rect()

#classes for our game objects
class Fist(pygame.sprite.Sprite):
    """moves a clenched fist on the screen, following the mouse"""
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite initializer
        self.image, self.rect = load_image('pacman.bmp', -1)
        self.punching = 0

    def update(self):
        "move the fist based on the mouse position"
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(5, 10)

    def punch(self, target):
        "returns true if the fist collides with the target"
        if not self.punching:
            self.punching = 1
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)

    def unpunch(self):
        "called to pull the fist back"
        self.punching = 0


class Chimp(pygame.sprite.Sprite):
    """moves a monkey critter across the screen. it can spin the
       monkey when it is punched."""
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite intializer
        self.image, self.rect = load_image('ghost.bmp', -1)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        
        self.move = 9
        self.direccion = random.randrange(5, 10)
        #self.rect.v_aleatoria_y = random.randrange(1, 10)
        self.dizzy = 0

    def update(self):
        "walk or spin, depending on the monkeys state"
        if self.dizzy:
            self._spin()
        else:
            self._walk()

    def _walk(self):
        "move the monkey across the screen, and turn at the ends"
        newpos = self.rect.move((self.move, self.direccion))

        if  self.rect.top < self.area.top or \
            self.rect.bottom > self.area.bottom or \
            self.rect.left < self.area.left or \
            self.rect.right > self.area.right:
            self.move = -self.move
            newpos = self.rect.move((self.move, 0))
            self.image = pygame.transform.flip(self.image, 1, 0)
        if self.rect.top < self.area.top:
            self.direccion = random.randrange(5,10)
            newpos = self.rect.move((self.move, self.direccion))
            self.image = pygame.transform.flip(self.image, 1, 0)
        if  self.rect.bottom > self.area.bottom:
            self.direccion = -random.randrange(5,10)
            newpos = self.rect.move((self.move, self.direccion))
            self.image = pygame.transform.flip(self.image, 1, 0)
        
            #mover arriba abajo

        self.rect = newpos 

    def _spin(self):
        "spin the monkey image"
        center = self.rect.center
        self.dizzy = self.dizzy + 12
        if self.dizzy >= 360:
            self.dizzy = 0
            self.image = self.original
        else:
            rotate = pygame.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)

    def punched(self):
        "this will cause the monkey to start spinning"
        if not self.dizzy:
            self.dizzy = 1
            self.original = self.image


def main():
    """this function is called when the program starts.
       it initializes everything it needs, then runs in
       a loop until the function returns."""
#Initialize Everything
    pygame.init()
    screen = pygame.display.set_mode((800, 600))
    pygame.display.set_caption('TE2003')
    pygame.mouse.set_visible(0)

#Create The Backgound
    background = pygame.Surface(screen.get_size())
    background = background.convert()
    background.fill((174, 255, 254))

#Put Text On The Background, Centered
    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("TE2003 Embebidos avanzados", 1, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width()/2)
        background.blit(text, textpos)

#Display The Background
    screen.blit(background, (0, 0))
    pygame.display.flip()

#Prepare Game Objects
    clock = pygame.time.Clock()
    whiff_sound = pygame.mixer.Sound('gunshot.wav')
    punch_sound = pygame.mixer.Sound('pacman-dies.wav')
    #
    # whiff_sound = pygame.mixer.music.play((r'C:\Users\L03038590\Documents\TE2003\mod4_linux_embebido\whiff.wav'))
    # punch_sound = pygame.mixer.music.play((r'C:\Users\L03038590\Documents\TE2003\mod4_linux_embebido\punch.wav'))
    chimp = Chimp()
    fist = Fist()
    allsprites = pygame.sprite.RenderPlain((fist, chimp))


#Main Loop
    going = True
    while going:
        clock.tick(60)

        #Handle Input Events
        for event in pygame.event.get():
            if event.type == QUIT:
                going = False
            elif event.type == KEYDOWN and event.key == K_ESCAPE:
                going = False
            elif event.type == MOUSEBUTTONDOWN:
                if fist.punch(chimp):
                    punch_sound.play() #punch
                    chimp.punched()
                else:
                    whiff_sound.play() #miss
            elif event.type == MOUSEBUTTONUP:
                fist.unpunch()

        allsprites.update()

        #Draw Everything
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

    pygame.quit()

#Game Over


#this calls the 'main' function when this script is executed
if __name__ == '__main__':
    main()
```
El siguiente código tiene el objetivo de hacer una imagen con extensión bmp como un ícono que permite ejecutar el código creado, además de que permite acceder a un archivo que contiene la ruta del archivo principal para así ejecutarlo.

```c
[Desktop Entry]
Name=My Name
Comment=My application which does this
Icon=/home/dafrifre/act_5/icon.bmp
Exec=/home/dafrifre/act_5/MOD4_Act_5.py
Type=Application
Encoding=UTF-8
Terminal=false
```

El siguiente código tiene la funcionalidad de acceder a la ruta del archivo principal y así poder ejecutarlo.

```c
cd ~/dafrifre/act_5/
python MOD4_Act_5.py
```

## Ejecución del código
Para poder ejecutar correctamente el juego debemos de tener todos los archivos necesarios dentro de una misma carpeta, puesto que al faltar alguno podemos hacer que los errores nos salten en la terminal.

![1](https://user-images.githubusercontent.com/100893800/171061494-118de91e-6fd1-4681-a9ba-138243944c43.png)

Podemos observar en las siguientes imagenes como al ejecutarse nuestro programa tenemos a Pac-man y a un fantasma interactuando cada que lo "comemos".

![3](https://user-images.githubusercontent.com/100893800/171058755-95d8ec19-be10-46d0-bcf8-c500375ce384.png)
![4](https://user-images.githubusercontent.com/100893800/171058780-ec7299f1-15c0-4e59-8c74-a07655fb2ccb.png)

## Enlace a video demostrativo:

https://youtu.be/G_AL_vK0qbA
