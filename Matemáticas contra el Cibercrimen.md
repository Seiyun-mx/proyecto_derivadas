# Matemáticas contra el Cibercrimen

Detectar un ataque DDoS midiendo qué tan rápido crece el tráfico.

## El caso: CyberShop MX

En el Buen Fin llegan 1,500 peticiones por segundo y el servidor soporta 10,000. En el segundo 120 ataca una botnet. El sistema **bloquea** si la aceleración pasa de 200 o la velocidad pasa de 8,000.

## Simulador

Segundo (t) Fuerza del ataque (a)

### 1. Velocidad: peticiones por segundo

### 2. Aceleración: la derivada de la velocidad

### 3. Comparar con los límites

### La gráfica

**Azul:** tráfico V(t). **Rosa:** recta tangente; su pendiente es la aceleración A(t).

### 4. ¿Cuándo se detecta?

## Fuerza bruta: tres modelos

Son ataques que prueban muchas contraseñas. Las cifras son ejemplos.

### Varianza

z = x − μσ

(18 − 4) / 1.41 = **9.9**

Fallos muy lejos de lo normal.

### Entropía de Shannon

H = −Σ p·log₂p

12 distintas: **3.58**

Muchos intentos sin repetir.

### Cadenas de Markov

P = p₁·p₂·…·pₙ

0.15·0.2⁵·0.8 = **0.004 %**

Seis fallos y un acierto es muy raro.

## Respuesta y resultados

1. **Captura** las peticiones.
2. **Calcula** la aceleración.
3. **Evalúa** los límites.
4. **Mitiga** con filtro o blackhole.

La presentación reporta detección en menos de **1 s**, **99 %** de filtrado y **0.1 %** de falsos positivos.

### El cálculo es el escudo de la infraestructura moderna.

La alerta amarilla desde A > 100 es un nivel de ejemplo añadido para esta web.