# PINNs para ecuaciones diferenciales ordinarias

Colección de casos resueltos con **redes neuronales informadas por la física** (*Physics-Informed Neural Networks*, PINNs), comparados con soluciones analíticas y métodos numéricos clásicos.

Cada caso es un notebook autocontenido que se abre en Google Colab con un clic y corre sin instalar nada en tu computadora. El objetivo es que sirvan para **aprender, enseñar y experimentar**: puedes cambiar parámetros, arquitecturas o ecuaciones y ver qué pasa.

## ¿Qué es una PINN?

Una red neuronal $y_\theta(t)$ que aprende la solución de una ecuación diferencial minimizando una pérdida con dos partes:

```math
\mathcal{L}(\theta) = \underbrace{\frac{1}{N_d}\sum_{i} \left( y_\theta(t_i) - y_i \right)^2}_{\text{datos y condiciones iniciales}} + \lambda \, \underbrace{\frac{1}{N_f}\sum_{j} \left( \mathcal{N}[y_\theta](t_j) \right)^2}_{\text{residuo de la EDO}}
```

Las derivadas del residuo se calculan con **diferenciación automática**, sin discretizar la ecuación.

## Casos disponibles

| # | Caso | Qué muestra | Framework | Notebook |
|---|------|-------------|-----------|----------|
| 01 | Oscilador armónico amortiguado | Red estándar vs. PINN con datos escasos: la física permite extrapolar | PyTorch | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/01_oscilador_amortiguado_red_vs_pinn.ipynb) |
| 02 | Decaimiento exponencial | Analítica vs. Runge-Kutta (RK4) vs. PINN: precisión, tiempo y continuidad | DeepXDE | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/02_decaimiento_exponencial_rk4_vs_pinn.ipynb) |

### 01 · Oscilador amortiguado: red estándar vs. PINN

Con solo 10 observaciones en $t \in [0, 0.4]$, la red estándar ajusta los datos pero falla fuera de ellos. La PINN, con la misma arquitectura, recupera la oscilación completa.

![Red estándar vs PINN](figuras/01_red_vs_pinn.png)

| Modelo | Error L2 global | L2 región con datos | L2 región sin datos |
|--------|-----------------|---------------------|---------------------|
| Red estándar | 1.64 | 3.9e-02 | 3.86 |
| **PINN** | **1.1e-02** | **7.1e-03** | **2.2e-02** |

<details>
<summary>Ver cómo aprende la PINN durante el entrenamiento</summary>

![Evolución de la PINN](figuras/01_evolucion_pinn.png)

</details>

### 02 · Decaimiento exponencial: analítica vs. RK4 vs. PINN

![Tres soluciones](figuras/02_tres_soluciones.png)

| Método | Error L2 relativo | Tiempo |
|--------|-------------------|--------|
| Runge-Kutta (RK4, h = 0.1) | 6.1e-07 | 0.0006 s |
| PINN [1, 32, 32, 32, 1] | 3.7e-04 | 28 s de entrenamiento · 0.001 s de evaluación |

En un problema directo y suave, **RK4 gana en precisión y velocidad**. La PINN, a cambio, entrega una función continua que se evalúa en cualquier $t$ sin interpolar.

## Próximos casos

- [ ] Ecuación logística
- [ ] Ecuación rígida (*stiff*)
- [ ] Sistema presa-depredador de Lotka-Volterra
- [ ] Ecuaciones de Bernoulli y Riccati
- [ ] Problema de valor de frontera
- [ ] Oscilador de Van der Pol
- [ ] Problemas inversos: estimar parámetros desconocidos a partir de datos (decaimiento, logística, sistema de Lorenz, oscilador amortiguado)

## Cómo usarlo

**En Google Colab (recomendado):** pulsa el botón *Open in Colab* del caso y ejecuta *Entorno de ejecución → Ejecutar todas*.

**En tu computadora:**

```bash
git clone https://github.com/ldherrerap/pinns-edo-casos.git
cd pinns-edo-casos
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Estructura

```
pinns-edo-casos/
├── notebooks/        # un notebook por caso, numerados
├── figuras/          # figuras de resultados usadas en este README
├── requirements.txt
├── CONTRIBUTING.md   # cómo proponer un caso nuevo o una mejora
└── LICENSE
```

## Contribuir

¿Encontraste un error, tienes una idea o quieres agregar un caso? Las contribuciones son bienvenidas. Revisa [CONTRIBUTING.md](CONTRIBUTING.md) o abre un *issue*.

## Referencias

- Raissi, M., Perdikaris, P. y Karniadakis, G. E. (2019). Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. *Journal of Computational Physics*, 378, 686–707.
- Lu, L., Meng, X., Mao, Z. y Karniadakis, G. E. (2021). DeepXDE: A deep learning library for solving differential equations. *SIAM Review*, 63(1), 208–228.
- Moseley, B. *So, what is a physics-informed neural network?* [benmoseley.blog](https://benmoseley.blog/my-research/so-what-is-a-physics-informed-neural-network/). El caso 01 está adaptado de su ejemplo.

## Autor

**Lenin Herrera Padilla** · Matemático (UNP) · Maestría en Inteligencia Artificial (UNI)
[GitHub](https://github.com/ldherrerap)

Distribuido bajo licencia [MIT](LICENSE).
