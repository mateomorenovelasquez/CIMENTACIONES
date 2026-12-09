# Contexto del proyecto de Cimentaciones

## Objetivo

Este repositorio conserva los archivos y el contexto del chat de estudio.
Debe permitir continuar los ejercicios desde otro equipo o móvil.

## Estructura

- `DIAPOSITIVAS/`: material del curso.
- `TALLERES/`: enunciados e imagen con fórmulas extra.
- `CHAT_COMPLETO.md`: copia del chat de Cimentaciones.
- `AGENTS.md`: reglas para cualquier agente nuevo.

## Archivos estudiados

- `DIAPOSITIVAS/5. CAPACIDAD DE CARGA CIMIENTOS PROFUNDOS.pdf`: 43 páginas.
- `DIAPOSITIVAS/6. CAPACIDAD DE CARGA CIMIENTOS SUPERFICIALES.pdf`: 52 páginas.
- `TALLERES/3. TALLER CAPACIDAD PROFUNDOS.pdf`: 1 página.
- `TALLERES/Taller Cimentaciones para estudiar para el examen final.pdf`: 2 páginas.
- `TALLERES/Formulas extras.png`: fórmulas adicionales permitidas.

Se encontraron ocho ejercicios. No deben resolverse sin una petición expresa.

## Método de trabajo pedido por Mateo

- Leer primero todo el material.
- Usar solo las fórmulas del proyecto.
- Avisar antes de usar una fuente externa.
- No inventar datos.
- Mostrar todas las unidades.
- Explicar cada cálculo paso a paso.
- Usar siempre el peso unitario saturado, `gamma_sat`, en estos ejercicios.

## Formato obligatorio

- Enunciado copiado.
- Datos con unidades.
- Pasos numerados.
- Fórmula a usar.
- Reemplazo.
- Cálculo.
- Resultado con unidades.
- Resultado final.
- Verificación.

## Fórmulas y temas hallados

Las diapositivas incluyen:

- Terzaghi, Meyerhof, Hansen, Vesic y Skempton.
- Agua, taludes, carga inclinada y carga excéntrica.
- SPT y CPT.
- Capacidad por punta y fuste.
- Fricción negativa y levantamiento.
- Grupos de pilotes.
- Pilotes hincados y carga lateral.
- Cimientos cajón.
- Factores de seguridad de la NSR-10.

Las fórmulas extra incluyen:

- `e0 = Gs*w`
- `ep = 0.70*e0`
- `gamma_sat = Gs*gamma_agua*(1+w)/(1+e0)`
- `Cc = 0.009*(LL-10)`
- `Cr = Cc/10`
- `C_alpha = 0.015*Cc`, cuando aplique.
- Fórmulas de `E` y `nu` con `Vp` y `Vs`.

## Método de asentamientos acordado

- Incremento de esfuerzo con método 2:1.
- `delta_sigma = Q/((B+z)*(L+z))`.
- Promedio con Simpson: `(sigma1+4*sigma2+sigma3)/6`.
- Llevar el bulbo hasta cerca del 10 % de la carga aplicada.
- Normalmente llega entre `2B` y `3B`.
- Consolidación primaria:
  `Sc = Cc*H/(1+e0)*log10((sigma0+delta_sigma)/sigma0)`.
- Consolidación secundaria:
  `Ss = C_alpha*H/(1+ef)*log10(t2/t1)`.

## Correcciones importantes del chat

- Para el Taller 3, Mateo indicó estos factores:
  - Suelo 1: `Nc = 80`, `Nq = 40`.
  - Suelo 2: `Nc = 100`, `Nq = 60`.
- La condición `S >= 3D` indica separación suficiente.
- Cumplirla no obliga a aumentar el diámetro.
- En punta se usa el esfuerzo a profundidad total.
- En fuste puede usarse el esfuerzo vertical promedio.

## Estado más reciente

El chat llegó al ejercicio 3 del taller final.
Se propusieron zapatas en las esquinas.
Se pidió usar un valor típico `E = 20 MPa` y `nu = 0.5`.
La solución calculó capacidad y asentamientos con los métodos 2:1 y Boussinesq.
El resultado reportado fue un asentamiento total de `14.54 cm`.

Antes de continuar, revisa `CHAT_COMPLETO.md`.
Ese archivo contiene los detalles y cálculos previos.
