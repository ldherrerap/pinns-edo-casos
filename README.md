# PINNs para ecuaciones diferenciales

Casos resueltos con **redes neuronales informadas por la física** (*Physics-Informed Neural Networks*, PINNs): problemas directos, en los que se conoce la ecuación y se busca la solución, y problemas inversos, en los que se estiman parámetros desconocidos a partir de observaciones.

Repositorio de la tesis de licenciatura en Matemática *Redes neuronales informadas por la física en la solución de ecuaciones diferenciales ordinarias*.

| | |
|---|---|
| **Autores** | Br. José Yeferson García Adrianzen · Br. Lenin Dixon Herrera Padilla (lenin.herrera.p@uni.pe) |
| **Asesor** | Dr. Flabio Alfonso Gutiérrez Segura |
| **Institución** | Universidad Nacional de Piura, Facultad de Ciencias, Escuela Profesional de Matemática |
| **Año** | 2026 |

## ¿Qué es una PINN?

Una red neuronal $N_\theta(t)$ que aprende la solución de una ecuación diferencial $\mathcal{F}[u](t)=0$ minimizando

```math
\mathcal{L}(\theta)=\underbrace{\frac{1}{N_f}\sum_{j=1}^{N_f}\mathcal{F}[N_\theta](t_j)^2}_{\text{residual de la ecuación}}+\underbrace{\big(N_\theta(t_0)-u_0\big)^2}_{\text{condición inicial}}+\underbrace{\frac{1}{N_d}\sum_{i=1}^{N_d}\big(N_\theta(t_i)-u_i\big)^2}_{\text{datos (si los hay)}}
```

Las derivadas del residual se calculan por **diferenciación automática**, sin discretizar la ecuación.

## Casos

| # | Caso | Tipo | Sección de la tesis | Abrir |
|---|------|------|---------------------|-------|
| 01 | Función de activación · red estándar vs. PINN · decaimiento exponencial | Directo | 4.1.1–4.1.4 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/01_activacion_comparacion_decaimiento.ipynb) |
| 02 | Ecuación logística (cambio de variable w = ln N) | Directo | 4.1.5 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/02_ecuacion_logistica.ipynb) |
| 03 | Oscilador armónico simple (2.º orden y sistema) | Directo | 4.1.6 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/03_oscilador_armonico_simple.ipynb) |
| 04 | Problema rígido (stiff): anclaje y restricción dura | Directo | 4.1.7 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/04_problema_rigido.ipynb) |
| 05 | Sistema de Lotka-Volterra | Directo | 4.1.8 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/05_lotka_volterra.ipynb) |
| 06 | Oscilador de alta frecuencia: tanh vs. seno (SIREN) | Directo | 4.1.9 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/06_oscilador_alta_frecuencia.ipynb) |
| 07 | Estimación de la tasa de contagio (ecuación logística) | Inverso | 4.1.10 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/07_inverso_ecuacion_logistica.ipynb) |
| 08 | Amortiguamiento y constante elástica con datos de un simulador | Inverso | 4.1.11 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/08_inverso_oscilador_amortiguado.ipynb) |
| 09 | Sistema de Lorenz: σ, ρ, β (régimen no caótico y caótico) | Inverso | 4.1.12 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/09_inverso_lorenz.ipynb) |
| 10 | Orden superior, coeficientes variables, Riccati, contorno, Van der Pol | Directo | 4.1.13 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ldherrerap/pinns-edo-casos/blob/main/notebooks/10_extension_otras_ecuaciones.ipynb) |

Cada notebook empieza con los datos informativos de la tesis y se ejecuta en Google Colab con *Entorno de ejecución → Ejecutar todas*.

## Red estándar vs. PINN

Misma arquitectura (1–32–32–32–1), mismo entrenamiento (Adam, 20 000 épocas): solo cambia la función de pérdida. Con 10 observaciones en $t\in[0;0{,}4]$, la red estándar ajusta los datos pero no extrapola; la PINN reproduce la oscilación completa.

![Evolución por épocas](figuras/red_estandar_vs_pinn_epocas.png)

## Datos

| Archivo | Uso |
|---|---|
| `datos/oscilador_amortiguado_aulaquest.csv` | 27 observaciones exportadas del simulador AulaQuest (notebook 08) |
| `datos/lorenz_rho15_no_caotico.csv` | Sistema de Lorenz con ρ = 15; datos del ejemplo oficial de DeepXDE (notebook 09) |
| `datos/lorenz_rho28_caotico.csv` | Sistema de Lorenz con ρ = 28, régimen caótico (notebook 09) |

## Instalación local

```bash
git clone https://github.com/ldherrerap/pinns-edo-casos.git
cd pinns-edo-casos
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Licencia

MIT. Ver [LICENSE](LICENSE).
