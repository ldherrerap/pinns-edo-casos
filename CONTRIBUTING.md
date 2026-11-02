# Cómo contribuir

¡Gracias por tu interés! Puedes ayudar de varias formas:

- **Reportar un error** o una explicación confusa: abre un *issue* indicando el notebook y la celda.
- **Mejorar un caso existente**: otra arquitectura, otro optimizador, una figura más clara.
- **Agregar un caso nuevo**: una EDO distinta, un problema inverso, una comparación con otro método.

## Flujo de trabajo

1. Haz un *fork* del repositorio.
2. Crea una rama con un nombre descriptivo: `git switch -c caso-logistica`.
3. Haz tus cambios y confírmalos con mensajes claros: `git commit -m "Añade caso 03: ecuación logística"`.
4. Sube la rama a tu fork y abre un *pull request* explicando qué cambiaste y por qué.

## Si agregas un caso nuevo

- Nombre del archivo: `notebooks/NN_nombre_del_caso.ipynb` (siguiente número libre, en minúsculas y con guiones bajos).
- Primera celda: título, botón de Colab, enunciado de la EDO, solución de referencia y una tabla con tipo de problema, framework y tiempo aproximado.
- Fija una semilla (`torch.manual_seed`, `dde.config.set_random_seed`) para que los resultados sean reproducibles.
- Compara siempre contra una referencia: solución analítica o un método numérico (RK4, `solve_ivp`, etc.).
- Reporta el **error L2 relativo** y, si aplica, el tiempo de cómputo.
- Termina con una celda de **conclusiones** que diga con honestidad qué funciona y qué no.
- El notebook debe correr completo con *Ejecutar todas* en Colab, sin `input()` ni rutas de Google Drive.
- Agrega el caso a la tabla del `README.md` y, si quieres, una figura en `figuras/`.

## Estilo

- Código y comentarios en español, con nombres de variables claros.
- Explica en celdas de texto el *porqué* de cada paso, no solo el *qué*.
