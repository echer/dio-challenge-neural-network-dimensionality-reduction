## O projeto foi implementado em python utilizando opencv para transformar a imagem da Lenna em escala de cinza e depois em preto e branco
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

```


```python
path = 'assets/lenna.png'
img = cv2.imread(path)
#cv2.imshow('lenna', img)
#cv2.waitKey(0)
#cv2.destroyAllWindows()
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title('lenna (original)')
plt.axis('off') # Optional: Hides axis tick values
plt.show() # Displays the figure window
```


    
![png](assets/output_1_0.png)
    



```python
# cores da escala obtidas manualmente do w3school: https://www.w3schools.com/colors/colors_shades.asp
gray_shades = [
    0, 8, 16, 24, 32, 40, 48, 56, 64, 72,
    80, 88, 96, 104, 105, 112, 120, 128,
    136, 144, 152, 160, 168, 169, 176,
    184, 190, 192, 200, 208, 211, 216,
    220, 224, 232, 240, 245, 248, 255
]
def nearest_grayscale_color(value):
    closest = gray_shades[0]
    closest_diff = abs(value - gray_shades[0])

    for v in gray_shades:
        diff = abs(value - v)

        if diff < closest_diff:
            closest_diff = diff
            closest = v

    #print("closest value:", closest)
    #print("diff:", closest_diff)
    return closest
```


```python
img_grayscale = img.copy()

img_width = img_grayscale.shape[1]
img_height = img_grayscale.shape[0]

for idx_w in range(img_width):
    for idx_h in range(img_height):
        # converte as cores rgb para escala de cinza utilizando o metodo de peso de iluminacao
        # apos obter o valor encontra a referencia mais aceitavel na tabela de cores de escala de cinza
        gray = 0.2989 * img_grayscale[idx_h, idx_w][2] + 0.5870 * img_grayscale[idx_h, idx_w][1] + 0.1140 * img_grayscale[idx_h, idx_w][0]
        closest_gray = nearest_grayscale_color(gray)
        img_grayscale[idx_h][idx_w] = [closest_gray, closest_gray, closest_gray]

cv2.imwrite('assets/lenna_grayscale.png', img_grayscale)
plt.imshow(cv2.cvtColor(img_grayscale, cv2.COLOR_BGR2RGB))
plt.title('lenna (gray scale)')
plt.axis('off') # Optional: Hides axis tick values
plt.show() # Displays the figure window
#cv2.imshow('lenna grayscale', img_grayscale)
#cv2.waitKey(0)
#cv2.destroyAllWindows()
```


    
![png](assets/output_3_0.png)
    



```python
def nearest_black_or_white_color(value):
    # converte as cores de escala de cinza para preto ou branco utilizando >= 128 = branco / < 128 = preto
    if value < 128:
        return [0,0,0]
    else:
        return [255,255,255]
```


```python
img_black_scale = img_grayscale.copy()

img_width = img_black_scale.shape[1]
img_height = img_black_scale.shape[0]

for idx_w in range(img_width):
    for idx_h in range(img_height):
        color = nearest_black_or_white_color(img_black_scale[idx_h, idx_w][0])# pega a posicao 0 pois as 3 cores estao iguais na escala de cinza
        img_black_scale[idx_h][idx_w] = color

cv2.imwrite('assets/lenna_black_scale.png', img_black_scale)
plt.imshow(cv2.cvtColor(img_black_scale, cv2.COLOR_BGR2RGB))
plt.title('lenna (black scale)')
plt.axis('off') # Optional: Hides axis tick values
plt.show() # Displays the figure window
#cv2.imshow('lenna black and white', img_black_scale)
#cv2.waitKey(0)
#cv2.destroyAllWindows()
```


    
![png](assets/output_5_0.png)
    

