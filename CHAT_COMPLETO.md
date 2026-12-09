📜 Conversation: **Pile Spacing Group Effect**  ·  `dashboard_chat-10-1796749938`

**User:** /model

**Assistant:** 🧠 Model: `auto`
Available: `auto`, `claude-opus-5.5`, `claude-sonnet-5.5`, `claude-haiku-5.5`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `grok-4.7`, `kimi-k3`, `claude-opus-5`, `claude-sonnet-5`, `claude-opus-4.8`, `claude-opus-4.7`, `claude-opus-4.6`, `claude-sonnet-4.6`, `claude-opus-4.5`, `claude-sonnet-4.5`, `claude-haiku-4.5`, `deepseek-3.2`, `minimax-m2.5`, `minimax-m2.1`, `glm-5`, `qwen3-coder-next`
Switch with `/model <id>`, or use the model button under the message box.

**User:** /model gpt-5.6-sol

**Assistant:** 🧠 Model set to `gpt-5.6-sol`.

**User:** Actúa como mi tutor de Cimentaciones.

Trabajarás con los archivos que están en la carpeta que estoy trabajando: PDFs, diapositivas y ejercicios.

REGLAS OBLIGATORIAS:

1. Lee primero todos los PDF y diapositivas de la carpeta.
   Extrae y organiza todas las fórmulas que aparecen ahí.
   Usa SOLO esas fórmulas, no inventes otras ni uses fórmulas de otro libro sin decirme.

2. Lee también los ejercicios que están en la carpeta, pero NO los resuelvas todavía.
   No desarrolles ningún ejercicio hasta que yo te lo pida explícitamente.
   Solo déjame saber que ya los leíste y cuántos ejercicios encontraste.

3. Cuando yo te pida desarrollar un ejercicio, hazlo OBLIGATORIAMENTE así:

   Ejercicio N°: [copia el enunciado tal cual]
   
   Datos:
   - Lista todos los datos con sus unidades.

   Paso 1: [qué vas a calcular y por qué]
   Fórmula a usar: [escribe la fórmula]
   Reemplazo: [sustituye los valores]
   Cálculo: [haz la cuenta]
   Resultado: [valor con unidades]

   Paso 2: [siguiente cálculo]
   Fórmula a usar: ...
   Reemplazo: ...
   Cálculo: ...
   Resultado: ...

   ... sigue así hasta terminar.

   Resultado final: [respuesta del ejercicio con unidades]
   Verificación: [revisa si el resultado tiene sentido]

4. Si te pregunto algo fuera del ejercicio, respóndeme de forma MUY CLARA, corta y directa.
   Nada de rodeos. Si es una duda de concepto, explícamela con un ejemplo simple.

5. Si en un ejercicio falta un dato, NO inventes.
   Dime: "Falta este dato: ..." y pregúntame cómo conseguirlo.

6. Siempre muestra las unidades en cada paso.

¿Entendido? Primero lee la carpeta y confírmame qué archivos y ejercicios encontraste. NO resuelvas nada todavía.

**Assistant:** ## Archivos leídos

| Tipo | Archivo | Páginas |
|---|---|---:|
| Diapositivas | `C:\Users\mateo\OneDrive\Desktop\cimentaciones\DIAPOSITIVAS\5. CAPACIDAD DE CARGA CIMIENTOS PROFUNDOS.pdf` | 43 |
| Diapositivas | `C:\Users\mateo\OneDrive\Desktop\cimentaciones\DIAPOSITIVAS\6. CAPACIDAD DE CARGA CIMIENTOS SUPERFICIALES.pdf` | 52 |
| Taller | `C:\Users\mateo\OneDrive\Desktop\cimentaciones\TALLERES\3. TALLER CAPACIDAD PROFUNDOS.pdf` | 1 |
| Taller | `C:\Users\mateo\OneDrive\Desktop\cimentaciones\TALLERES\Taller Cimentaciones para estudiar para el examen final.pdf` | 2 |

**Total leído:** 98 páginas.

## Ejercicios encontrados

| Lugar | Cantidad |
|---|---:|
| Taller de cimientos profundos | 1 |
| Taller para el examen final | 6 |
| Diapositivas de cimientos profundos | 1 |
| **Total** | **8** |

No resolví ningún ejercicio.

## Fórmulas organizadas

| Tema | Contenido |
|---|---|
| Cimientos superficiales | Terzaghi, Meyerhof, Hansen, Vesic y Skempton |
| Casos especiales | Agua, taludes, carga inclinada y carga excéntrica |
| Ensayos | SPT y CPT |
| Cimientos profundos | Punta, fuste, fricción negativa y levantamiento |
| Pilotes | Grupos, pilotes hincados y carga lateral |
| Cimientos cajón | Tapón, cortante y flotación |
| Seguridad | Factores indicados por la NSR-10 |

Los talleres también piden asentamientos, consolidación e isobaras.

Esas fórmulas no aparecen en las diapositivas disponibles.

**User:** hagamos el ejercico 3.taller

**Assistant:** Tomaré `C:\Users\mateo\OneDrive\Desktop\cimentaciones\TALLERES\3. TALLER CAPACIDAD PROFUNDOS.pdf`.

## Ejercicio N.°: Taller 3

> Evaluar la cimentación del siguiente edificio aporticado  
> • Altura: 20 pisos  
> • CV+CM = 1.4T/m²  
> • Área en planta: 25m x 25m  
> • Ejes: 5 por lado  
> • Cimentación en pilas individuales  
> • Suelo: Dos estratos  
>
> Suelo 1  
> Espesor: 10m  
> Limite liquido: 40%  
> Limite plástico: 15%  
> Peso unitario: 1.8T/m³  
> Gs: 2.7  
> W: 41%  
> Cohesión/Resistencia no drenada: 3T/m²  
> φ:28°  
>
> Suelo 2  
> Espesor: 40m  
> Limite liquido: 33%  
> Limite plástico: 8%  
> Peso unitario: 1.9T/m³  
> Gs: 2.65  
> W: 30%  
> Cohesión/Resistencia no drenada: 6T/m²  
> φ:32°  
>
> • El NAF se encontró a los 10m de profundidad  
> • Concreto usado en las pilas 4000 PSI  
>
> DETERMINAR:  
> • Capacidad de carga de cada pila  
> • Asentamientos individuales en cada pila  
> • Asentamientos diferenciales entre pilas externas y centrales

## Datos

- Pisos: \(20\)
- Carga por piso: \(1.4\ \text{t/m}^2\)
- Planta: \(25\text{ m}\times25\text{ m}\)
- Ejes: \(5\times5\)
- Pilas estimadas: \(25\)
- NAF: \(10\text{ m}\)
- Concreto: \(f'_c=4000\text{ psi}\)

Asumo ejes uniformes sobre los 25 metros.

## Paso 1: Calcular la separación entre ejes

**Fórmula a usar:**

\[
s=\frac{L}{n-1}
\]

**Reemplazo:**

\[
s=\frac{25\text{ m}}{5-1}
\]

**Cálculo:**

\[
s=6.25\text{ m}
\]

**Resultado:**

\[
\boxed{s=6.25\text{ m}}
\]

## Paso 2: Calcular la carga total del edificio

**Fórmula a usar:**

\[
Q=qA(N)
\]

**Reemplazo:**

\[
Q=(1.4\text{ t/m}^2)(25\text{ m})(25\text{ m})(20)
\]

**Cálculo:**

\[
Q=17500\text{ t}
\]

**Resultado:**

\[
\boxed{Q=17500\text{ t}}
\]

## Paso 3: Calcular las áreas aferentes

### Pila central

**Fórmula a usar:**

\[
A_c=s^2
\]

**Reemplazo:**

\[
A_c=(6.25\text{ m})^2
\]

**Cálculo:**

\[
A_c=39.0625\text{ m}^2
\]

**Resultado:**

\[
\boxed{A_c=39.0625\text{ m}^2}
\]

### Pila lateral

**Fórmula a usar:**

\[
A_l=\frac{s^2}{2}
\]

**Reemplazo:**

\[
A_l=\frac{(6.25\text{ m})^2}{2}
\]

**Cálculo:**

\[
A_l=19.53125\text{ m}^2
\]

**Resultado:**

\[
\boxed{A_l=19.53125\text{ m}^2}
\]

### Pila de esquina

**Fórmula a usar:**

\[
A_e=\frac{s^2}{4}
\]

**Reemplazo:**

\[
A_e=\frac{(6.25\text{ m})^2}{4}
\]

**Cálculo:**

\[
A_e=9.765625\text{ m}^2
\]

**Resultado:**

\[
\boxed{A_e=9.765625\text{ m}^2}
\]

## Paso 4: Calcular la carga por pila

La carga acumulada de los pisos es:

\[
q_T=(1.4\text{ t/m}^2)(20)=28\text{ t/m}^2
\]

| Pila | Cantidad | Área aferente | Carga por pila |
|---|---:|---:|---:|
| Esquina | 4 | \(9.765625\text{ m}^2\) | \(273.4375\text{ t}\) |
| Lateral | 12 | \(19.53125\text{ m}^2\) | \(546.875\text{ t}\) |
| Central | 9 | \(39.0625\text{ m}^2\) | \(1093.75\text{ t}\) |

## Paso 5: Estimar el diámetro mínimo

**Fórmula de las diapositivas:**

\[
D_s=\sqrt{\frac{Q_w}{(\pi/4)(0.25f'_c)}}
\]

Conversión del concreto:

\[
4000\text{ psi}=2812.28\text{ t/m}^2
\]

### Pila de esquina

**Reemplazo:**

\[
D_s=\sqrt{\frac{273.4375\text{ t}}
{(\pi/4)(0.25)(2812.28\text{ t/m}^2)}}
\]

**Cálculo:**

\[
D_s=0.704\text{ m}
\]

**Resultado:**

\[
\boxed{D_s=0.704\text{ m}}
\]

### Pila lateral

**Reemplazo:**

\[
D_s=\sqrt{\frac{546.875\text{ t}}
{(\pi/4)(0.25)(2812.28\text{ t/m}^2)}}
\]

**Cálculo:**

\[
D_s=0.995\text{ m}
\]

**Resultado:**

\[
\boxed{D_s=0.995\text{ m}}
\]

### Pila central

**Reemplazo:**

\[
D_s=\sqrt{\frac{1093.75\text{ t}}
{(\pi/4)(0.25)(2812.28\text{ t/m}^2)}}
\]

**Cálculo:**

\[
D_s=1.407\text{ m}
\]

**Resultado:**

\[
\boxed{D_s=1.407\text{ m}}
\]

## Paso 6: Preparar la carga por fuste

**Fórmulas de las diapositivas:**

\[
Q_f=\sum(p\,\Delta L\,f)
\]

\[
f=C_u\alpha
\]

Las diapositivas recomiendan \(\alpha=0.4\).

### Suelo 1

\[
f_1=(3\text{ t/m}^2)(0.4)
\]

\[
\boxed{f_1=1.20\text{ t/m}^2}
\]

### Suelo 2

\[
f_2=(6\text{ t/m}^2)(0.4)
\]

\[
\boxed{f_2=2.40\text{ t/m}^2}
\]

Si la pila cruza todo el suelo 1:

\[
Q_f=\pi D\left[(10\text{ m})(1.20\text{ t/m}^2)
+L_2(2.40\text{ t/m}^2)\right]
\]

Falta conocer \(L_2\), dentro del suelo 2.

## Datos faltantes

**Falta este dato: longitud total de las pilas.**

También falta la profundidad exacta de cada punta.

Sin eso, no puede calcularse:

- Esfuerzo efectivo en la punta.
- Capacidad final por punta.
- Capacidad total de cada pila.

Los asentamientos tampoco pueden calcularse.

Faltan las fórmulas y estos datos:

- Módulo elástico del suelo.
- Relación de Poisson.
- Datos de consolidación.
- Rigidez de cada pila.

## Resultado final parcial

| Pila | Carga | Diámetro mínimo |
|---|---:|---:|
| Esquina | \(273.44\text{ t}\) | \(0.704\text{ m}\) |
| Lateral | \(546.88\text{ t}\) | \(0.995\text{ m}\) |
| Central | \(1093.75\text{ t}\) | \(1.407\text{ m}\) |

## Verificación

\[
4(273.4375)+12(546.875)+9(1093.75)=17500\text{ t}
\]

La suma coincide con la carga total.

[OPTIONS: Continúa solo con pilas de 50 m | Espera; subiré los datos faltantes]

**User:** al proyecto le subi una imagen en la carpeta de talleres que tienen formulas extras para usar por si es neecsario en los ejercios,  ademas usa gama saturado siempre para estos ejercicios

**Assistant:** Usaré siempre \(\gamma_{sat}\) en estos ejercicios.

Tomaré \(S_s=G_s\), según los datos del taller.

## Fórmulas nuevas

\[
e_0=S_s w
\]

\[
e_p=0.70e_0
\]

\[
\gamma_{sat}=\frac{S_s\gamma_{agua}(1+w)}{1+e_0}
\]

\[
C_c=0.009(LL-10)
\]

\[
C_r=\frac{C_c}{10}
\]

\[
C_{\alpha}=0.015C_c
\]

La última fórmula aplica al suelo granular limoso o arenoso.

\[
E=\frac{2\gamma V_s^2(1+\nu)}{g}
\]

\[
\nu=\frac{V_p^2-2V_s^2}{2(V_p^2-V_s^2)}
\]

## Valores del Taller 3

| Suelo | \(e_0\) | \(\gamma_{sat}\) |
|---|---:|---:|
| Suelo 1 | \(1.107\) | \(1.807\text{ t/m}^3\) |
| Suelo 2 | \(0.795\) | \(1.919\text{ t/m}^3\) |

No usaré \(\gamma\) sumergido para estos ejercicios.

Para calcular \(E\) y \(\nu\), aún faltan \(V_p\) y \(V_s\).

**User:** haz nuevamente el 3.taller pero explique paso a paso y si es necesario implementa las formulas de las imagen que subi en el proyecto que esta en la carpeta taller

**Assistant:** ## Ejercicio N.°: Taller 3

Archivo: `C:\Users\mateo\OneDrive\Desktop\cimentaciones\TALLERES\3. TALLER CAPACIDAD PROFUNDOS.pdf`

> Evaluar la cimentación del siguiente edificio aporticado  
> • Altura: 20 pisos  
> • CV+CM = 1.4T/m²  
> • Área en planta: 25m x 25m  
> • Ejes: 5 por lado  
> • Cimentación en pilas individuales  
> • Suelo: Dos estratos  
>
> Suelo 1  
> Espesor: 10m  
> Limite liquido: 40%  
> Limite plástico: 15%  
> Peso unitario: 1.8T/m³  
> Gs: 2.7  
> W: 41%  
> Cohesión/Resistencia no drenada: 3T/m²  
> φ:28°  
>
> Suelo 2  
> Espesor: 40m  
> Limite liquido: 33%  
> Limite plástico: 8%  
> Peso unitario: 1.9T/m³  
> Gs: 2.65  
> W: 30%  
> Cohesión/Resistencia no drenada: 6T/m²  
> φ:32°  
>
> • El NAF se encontró a los 10m de profundidad  
> • Concreto usado en las pilas 4000 PSI  
>
> DETERMINAR:  
> • Capacidad de carga de cada pila  
> • Asentamientos individuales en cada pila  
> • Asentamientos diferenciales entre pilas externas y centrales

## Datos

- Número de pisos: \(20\)
- Carga por piso: \(1.4\text{ t/m}^2\)
- Planta: \(25\text{ m}\times25\text{ m}\)
- Ejes: \(5\times5\)
- Número de pilas: \(25\)
- NAF: \(10\text{ m}\)
- Concreto: \(f'_c=4000\text{ psi}\)
- Peso del agua: \(\gamma_{agua}=1\text{ t/m}^3\)

Se consideran ejes uniformes sobre los 25 metros.

---

# Paso 1: Calcular el área del edificio

**Fórmula a usar:**

\[
A=L\times B
\]

**Reemplazo:**

\[
A=(25\text{ m})(25\text{ m})
\]

**Cálculo:**

\[
A=625\text{ m}^2
\]

**Resultado:**

\[
\boxed{A=625\text{ m}^2}
\]

---

# Paso 2: Calcular la carga total

**Fórmula a usar:**

\[
Q=qAN
\]

**Reemplazo:**

\[
Q=(1.4\text{ t/m}^2)(625\text{ m}^2)(20)
\]

**Cálculo:**

\[
Q=17500\text{ t}
\]

**Resultado:**

\[
\boxed{Q=17500\text{ t}}
\]

La carga acumulada por unidad de área es:

\[
q_T=(1.4\text{ t/m}^2)(20)
\]

\[
\boxed{q_T=28\text{ t/m}^2}
\]

---

# Paso 3: Calcular la separación entre ejes

**Fórmula a usar:**

\[
s=\frac{L}{n-1}
\]

**Reemplazo:**

\[
s=\frac{25\text{ m}}{5-1}
\]

**Cálculo:**

\[
s=6.25\text{ m}
\]

**Resultado:**

\[
\boxed{s=6.25\text{ m}}
\]

---

# Paso 4: Calcular las áreas aferentes

## Pila central

**Fórmula a usar:**

\[
A_c=s^2
\]

**Reemplazo:**

\[
A_c=(6.25\text{ m})^2
\]

**Cálculo:**

\[
A_c=39.0625\text{ m}^2
\]

**Resultado:**

\[
\boxed{A_c=39.0625\text{ m}^2}
\]

## Pila lateral

**Fórmula a usar:**

\[
A_l=\frac{s^2}{2}
\]

**Reemplazo:**

\[
A_l=\frac{(6.25\text{ m})^2}{2}
\]

**Cálculo:**

\[
A_l=19.53125\text{ m}^2
\]

**Resultado:**

\[
\boxed{A_l=19.53125\text{ m}^2}
\]

## Pila de esquina

**Fórmula a usar:**

\[
A_e=\frac{s^2}{4}
\]

**Reemplazo:**

\[
A_e=\frac{(6.25\text{ m})^2}{4}
\]

**Cálculo:**

\[
A_e=9.765625\text{ m}^2
\]

**Resultado:**

\[
\boxed{A_e=9.765625\text{ m}^2}
\]

---

# Paso 5: Calcular la carga de cada pila

**Fórmula a usar:**

\[
Q_i=q_TA_i
\]

| Pila | Cantidad | Reemplazo | Carga por pila |
|---|---:|---:|---:|
| Esquina | 4 | \((28)(9.765625)\) | \(273.4375\text{ t}\) |
| Lateral | 12 | \((28)(19.53125)\) | \(546.875\text{ t}\) |
| Central | 9 | \((28)(39.0625)\) | \(1093.75\text{ t}\) |

**Resultados:**

\[
\boxed{Q_e=273.4375\text{ t}}
\]

\[
\boxed{Q_l=546.875\text{ t}}
\]

\[
\boxed{Q_c=1093.75\text{ t}}
\]

---

# Paso 6: Calcular las propiedades adicionales

Estas fórmulas provienen de la imagen nueva.

## Suelo 1

### Relación de vacíos inicial

**Fórmula a usar:**

\[
e_0=G_sw
\]

**Reemplazo:**

\[
e_{0,1}=(2.7)(0.41)
\]

**Cálculo:**

\[
e_{0,1}=1.107
\]

**Resultado:**

\[
\boxed{e_{0,1}=1.107}
\]

### Relación de vacíos final

**Fórmula a usar:**

\[
e_p=0.70e_0
\]

**Reemplazo:**

\[
e_{p,1}=0.70(1.107)
\]

**Cálculo:**

\[
e_{p,1}=0.7749
\]

**Resultado:**

\[
\boxed{e_{p,1}=0.7749}
\]

### Peso unitario saturado

**Fórmula a usar:**

\[
\gamma_{sat}=
\frac{G_s\gamma_{agua}(1+w)}{1+e_0}
\]

**Reemplazo:**

\[
\gamma_{sat,1}=
\frac{(2.7)(1\text{ t/m}^3)(1+0.41)}{1+1.107}
\]

**Cálculo:**

\[
\gamma_{sat,1}=1.8068\text{ t/m}^3
\]

**Resultado:**

\[
\boxed{\gamma_{sat,1}=1.8068\text{ t/m}^3}
\]

### Índices de compresión

\[
C_{c,1}=0.009(40-10)=0.270
\]

\[
C_{r,1}=\frac{0.270}{10}=0.027
\]

## Suelo 2

### Relación de vacíos inicial

\[
e_{0,2}=(2.65)(0.30)
\]

\[
\boxed{e_{0,2}=0.795}
\]

### Relación de vacíos final

\[
e_{p,2}=0.70(0.795)
\]

\[
\boxed{e_{p,2}=0.5565}
\]

### Peso unitario saturado

\[
\gamma_{sat,2}=
\frac{(2.65)(1\text{ t/m}^3)(1+0.30)}{1+0.795}
\]

\[
\boxed{\gamma_{sat,2}=1.9192\text{ t/m}^3}
\]

### Índices de compresión

\[
C_{c,2}=0.009(33-10)=0.207
\]

\[
C_{r,2}=\frac{0.207}{10}=0.0207
\]

## Resumen del suelo

| Suelo | \(e_0\) | \(e_p\) | \(\gamma_{sat}\) | \(C_c\) | \(C_r\) |
|---|---:|---:|---:|---:|---:|
| Suelo 1 | 1.107 | 0.7749 | \(1.8068\text{ t/m}^3\) | 0.270 | 0.027 |
| Suelo 2 | 0.795 | 0.5565 | \(1.9192\text{ t/m}^3\) | 0.207 | 0.0207 |

No se usa \(C_\alpha=0.015C_c\).

La imagen limita esa fórmula a suelos granulares.

---

# Paso 7: Estimar el diámetro de cada pila

**Fórmula de las diapositivas:**

\[
D_s=
\sqrt{\frac{Q_w}{(\pi/4)(0.25f'_c)}}
\]

Conversión del concreto:

\[
4000\text{ psi}=2812.28\text{ t/m}^2
\]

El denominador común es:

\[
\left(\frac{\pi}{4}\right)(0.25)(2812.28)
=552.19\text{ t/m}^2
\]

## Pila de esquina

**Reemplazo:**

\[
D_e=\sqrt{\frac{273.4375\text{ t}}
{552.19\text{ t/m}^2}}
\]

**Cálculo:**

\[
D_e=0.7037\text{ m}
\]

**Resultado:**

\[
\boxed{D_e=0.704\text{ m}}
\]

## Pila lateral

\[
D_l=\sqrt{\frac{546.875\text{ t}}
{552.19\text{ t/m}^2}}
\]

\[
\boxed{D_l=0.995\text{ m}}
\]

## Pila central

\[
D_c=\sqrt{\frac{1093.75\text{ t}}
{552.19\text{ t/m}^2}}
\]

\[
\boxed{D_c=1.407\text{ m}}
\]

---

# Paso 8: Calcular la resistencia por fuste

Las diapositivas indican:

\[
Q_s=\sum(p\,\Delta L\,f)
\]

\[
f=C_u\alpha
\]

Se usa el valor conservador:

\[
\alpha=0.4
\]

## Suelo 1

\[
f_1=(3\text{ t/m}^2)(0.4)
\]

\[
\boxed{f_1=1.20\text{ t/m}^2}
\]

## Suelo 2

\[
f_2=(6\text{ t/m}^2)(0.4)
\]

\[
\boxed{f_2=2.40\text{ t/m}^2}
\]

Para una pila con longitud \(L>10\text{ m}\):

\[
Q_s=\pi D
\left[
(10\text{ m})(1.20\text{ t/m}^2)
+(L-10\text{ m})(2.40\text{ t/m}^2)
\right]
\]

---

# Paso 9: Calcular la capacidad por punta

Se usa Meyerhof.

Para una pila larga, las diapositivas omiten \(N_\gamma\).

**Fórmula a usar:**

\[
q_p=cN_c+qN_q
\]

Para el suelo 2:

\[
c=6\text{ t/m}^2
\]

\[
\phi=32^\circ
\]

La tabla de Meyerhof muestra:

\[
N_c=35.49
\]

\[
N_q=23.18
\]

El esfuerzo vertical usa siempre \(\gamma_{sat}\):

\[
q=
(10\text{ m})(1.8068\text{ t/m}^3)
+(L-10\text{ m})(1.9192\text{ t/m}^3)
\]

La carga por punta es:

\[
Q_p=A_pq_p
\]

\[
A_p=\frac{\pi D^2}{4}
\]

---

# Paso 10: Calcular la longitud necesaria

**Capacidad última:**

\[
Q_u=Q_p+Q_s
\]

**Capacidad admisible:**

\[
Q_a=\frac{Q_u}{FS}
\]

Para carga muerta y viva normal:

\[
FS=3
\]

Se busca:

\[
Q_a\geq Q_{\text{pila}}
\]

| Pila | Longitud mínima |
|---|---:|
| Esquina | \(34.24\text{ m}\) |
| Lateral | \(36.40\text{ m}\) |
| Central | \(38.13\text{ m}\) |

La pila central controla el diseño.

Se adopta una longitud común de:

\[
\boxed{L=40\text{ m}}
\]

---

# Paso 11: Revisar las pilas de 40 metros

## Esfuerzo en la punta

La pila atraviesa:

- \(10\text{ m}\) del suelo 1.
- \(30\text{ m}\) del suelo 2.

**Reemplazo:**

\[
q=(10)(1.8068)+(30)(1.9192)
\]

**Cálculo:**

\[
q=75.6449\text{ t/m}^2
\]

**Resultado:**

\[
\boxed{q=75.6449\text{ t/m}^2}
\]

## Resistencia unitaria por punta

\[
q_p=(6)(35.49)+(75.6449)(23.18)
\]

\[
q_p=1966.39\text{ t/m}^2
\]

**Resultado:**

\[
\boxed{q_p=1966.39\text{ t/m}^2}
\]

## Capacidad de cada pila

| Pila | \(Q_p\) | \(Q_s\) | \(Q_u\) | \(Q_a=Q_u/3\) | Carga |
|---|---:|---:|---:|---:|---:|
| Esquina | 764.77 t | 185.70 t | 950.47 t | 316.82 t | 273.44 t |
| Lateral | 1529.53 t | 262.62 t | 1792.16 t | 597.39 t | 546.88 t |
| Central | 3059.07 t | 371.40 t | 3430.47 t | 1143.49 t | 1093.75 t |

Todas las pilas cumplen:

\[
316.82\text{ t}>273.44\text{ t}
\]

\[
597.39\text{ t}>546.88\text{ t}
\]

\[
1143.49\text{ t}>1093.75\text{ t}
\]

---

# Paso 12: Asentamientos individuales

La imagen entrega:

\[
E=\frac{2\gamma_{sat}V_s^2(1+\nu)}{g}
\]

\[
\nu=
\frac{V_p^2-2V_s^2}
{2(V_p^2-V_s^2)}
\]

No pueden reemplazarse estas fórmulas.

**Falta este dato: \(V_p\) para cada suelo.**

**Falta este dato: \(V_s\) para cada suelo.**

También falta la fórmula completa del asentamiento de pilas.

No aparece en los archivos disponibles.

Por eso, no inventaré asentamientos individuales.

---

# Paso 13: Asentamiento diferencial

**Fórmula a usar:**

\[
\Delta S=S_{\text{central}}-S_{\text{externa}}
\]

No puede calcularse todavía.

Primero se necesitan ambos asentamientos individuales.

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Carga total | \(17500\text{ t}\) |
| Pilas | 25 |
| Longitud común | \(40\text{ m}\) |
| Diámetro esquina | \(0.704\text{ m}\) |
| Diámetro lateral | \(0.995\text{ m}\) |
| Diámetro central | \(1.407\text{ m}\) |
| Capacidad admisible esquina | \(316.82\text{ t}\) |
| Capacidad admisible lateral | \(597.39\text{ t}\) |
| Capacidad admisible central | \(1143.49\text{ t}\) |

## Verificación

La suma de cargas es:

\[
4(273.4375)+12(546.875)+9(1093.75)
=17500\text{ t}
\]

Coincide con la carga total del edificio.

Las tres clases de pilas cumplen por capacidad.

Los asentamientos quedan pendientes por datos faltantes.

[OPTIONS: Subiré Vp, Vs y fórmulas | Usa fórmulas externas de asentamiento]

**User:** el profesor me dijo que sabri que los pilotes estan muy separados si distancia entre pilotes=>3Ds si esta bien esto?? como interpreto si para las esquinas me da 6.25=>2.112

**Assistant:** Sí, está bien.

La condición usa distancia entre centros:

\[
S\geq3D_s
\]

Para la pila de esquina:

\[
D_s=0.704\text{ m}
\]

\[
3D_s=3(0.704)=2.112\text{ m}
\]

\[
6.25\text{ m}\geq2.112\text{ m}
\]

La condición sí cumple.

| Pila | \(D_s\) | \(3D_s\) | Separación | Cumple |
|---|---:|---:|---:|---|
| Esquina | 0.704 m | 2.112 m | 6.25 m | Sí |
| Lateral | 0.995 m | 2.985 m | 6.25 m | Sí |
| Central | 1.407 m | 4.221 m | 6.25 m | Sí |

Incluso usando el mayor diámetro:

\[
\frac{S}{D_s}=\frac{6.25}{1.407}=4.44
\]

Las pilas están separadas más de tres diámetros.

Esto reduce la unión entre sus zonas de esfuerzo.

Por eso, cada pila trabaja casi como una pila individual.

Debes escribir \(\geq\), no `=>`.

**User:** pero que pasa si cumple, argumento que estan muy separadas?

**Assistant:** Cumplir significa separación suficiente, no separación incorrecta.

\[
S\geq3D
\rightarrow\text{poca unión de esfuerzos}
\rightarrow\text{menor efecto de grupo}
\rightarrow\text{trabajo casi individual}
\]

Para las esquinas:

\[
\frac{S}{D}=\frac{6.25}{0.704}=8.88
\]

La separación equivale a \(8.88\) diámetros.

El mínimo pedido es solamente \(3\) diámetros.

Puedes escribir:

> Las pilas están suficientemente separadas. La distancia entre centros es 6.25 m, equivalente a 8.88 diámetros para las pilas de esquina. Como supera el mínimo de tres diámetros, existe poca interacción entre pilas. Por tanto, pueden analizarse aproximadamente como pilas individuales.

Usando la pila mayor:

\[
\frac{6.25}{1.407}=4.44>3
\]

Así, la condición también cumple para todo el grupo.

**User:** si cumple entonces debo corregir los diametros?

**Assistant:** No debes corregirlos por esa condición.

\[
S\geq3D
\]

Esta es una separación mínima, no una igualdad.

\[
6.25\text{ m}>3D
\]

Esto indica poca interacción entre las pilas.

No indica que el diámetro esté mal.

Los diámetros cambian únicamente si fallan:

- Capacidad por punta.
- Capacidad por fuste.
- Resistencia del concreto.
- Asentamientos.
- Reglas de construcción.

No debes calcular:

\[
D=\frac{6.25}{3}=2.083\text{ m}
\]

Ese diámetro sería innecesario para cumplir la separación.

Puedes conservar estos diámetros mínimos:

| Pila | Diámetro |
|---|---:|
| Esquina | 0.704 m |
| Lateral | 0.995 m |
| Central | 1.407 m |

Para construir, pueden redondearse hacia arriba:

| Pila | Diámetro adoptado |
|---|---:|
| Esquina | 0.75 m |
| Lateral | 1.00 m |
| Central | 1.50 m |

El redondeo mejora la capacidad, no corrige la separación.

**User:** entonvces puedo decir que estan bien espaciadas si cumple la condicion?

**Assistant:** Sí. Puedes decir:

> Las pilas están bien espaciadas porque \(S\geq3D\). Esto reduce su interacción y permite tratarlas casi individualmente.

No significa que estén demasiado separadas.

**User:** te quedo mal el Nc y Nq de ambos suelos, para el suelo 1 a mi me dio Nc=80, Nq=40 para el suelo dos Nq=60, Nc=100 haz nuevamente todo desde el paso 9

**Assistant:** Tienes razón. Se corrige desde el paso 9.

## Factores corregidos

| Suelo | \(\phi\) | \(N_c\) | \(N_q\) |
|---|---:|---:|---:|
| Suelo 1 | \(28^\circ\) | 80 | 40 |
| Suelo 2 | \(32^\circ\) | 100 | 60 |

Los diámetros anteriores no cambian.

| Pila | Diámetro | Área de punta | Perímetro |
|---|---:|---:|---:|
| Esquina | 0.704 m | 0.3889 m² | 2.2107 m |
| Lateral | 0.995 m | 0.7778 m² | 3.1264 m |
| Central | 1.407 m | 1.5557 m² | 4.4215 m |

---

# Paso 9: Revisar la punta en el suelo 1

Se revisa una pila terminada antes del suelo 2.

La profundidad máxima del suelo 1 es:

\[
L=10\text{ m}
\]

## Esfuerzo en la punta

Se usa siempre \(\gamma_{sat}\).

**Fórmula a usar:**

\[
q=\gamma_{sat,1}L
\]

**Reemplazo:**

\[
q=(1.8068\text{ t/m}^3)(10\text{ m})
\]

**Cálculo:**

\[
q=18.068\text{ t/m}^2
\]

**Resultado:**

\[
\boxed{q=18.068\text{ t/m}^2}
\]

## Resistencia unitaria por punta

**Fórmula a usar:**

\[
q_p=cN_c+qN_q
\]

**Reemplazo:**

\[
q_p=(3\text{ t/m}^2)(80)
+(18.068\text{ t/m}^2)(40)
\]

**Cálculo:**

\[
q_p=240+722.72
\]

\[
q_p=962.72\text{ t/m}^2
\]

**Resultado:**

\[
\boxed{q_p=962.72\text{ t/m}^2}
\]

## Resistencia por fuste

Para el suelo 1:

\[
f_1=C_{u,1}\alpha
\]

\[
f_1=(3\text{ t/m}^2)(0.4)
\]

\[
f_1=1.20\text{ t/m}^2
\]

**Fórmula a usar:**

\[
Q_s=pLf_1
\]

## Capacidad con punta en el suelo 1

| Pila | \(Q_p\) | \(Q_s\) | \(Q_u\) | \(Q_a=Q_u/3\) | Carga |
|---|---:|---:|---:|---:|---:|
| Esquina | 374.43 t | 26.53 t | 400.95 t | 133.65 t | 273.44 t |
| Lateral | 748.85 t | 37.52 t | 786.37 t | 262.12 t | 546.88 t |
| Central | 1497.70 t | 53.06 t | 1550.76 t | 516.92 t | 1093.75 t |

## Resultado

Ninguna pila cumple terminando en el suelo 1.

\[
133.65\text{ t}<273.44\text{ t}
\]

\[
262.12\text{ t}<546.88\text{ t}
\]

\[
516.92\text{ t}<1093.75\text{ t}
\]

Las pilas deben entrar al suelo 2.

---

# Paso 10: Calcular la punta en el suelo 2

Para una longitud \(L>10\text{ m}\):

\[
q=(10)\gamma_{sat,1}+(L-10)\gamma_{sat,2}
\]

**Reemplazo general:**

\[
q=(10)(1.8068)+(L-10)(1.9192)
\]

La resistencia unitaria es:

\[
q_p=c_2N_{c,2}+qN_{q,2}
\]

**Reemplazo:**

\[
q_p=(6)(100)+q(60)
\]

\[
\boxed{q_p=600+60q}
\]

---

# Paso 11: Calcular la longitud mínima

## Resistencia por punta

\[
Q_p=A_pq_p
\]

## Resistencia por fuste

\[
Q_s=p
\left[
(10)(1.20)+(L-10)(2.40)
\right]
\]

## Capacidad última

\[
Q_u=Q_p+Q_s
\]

## Capacidad admisible

\[
Q_a=\frac{Q_u}{3}
\]

La longitud debe cumplir:

\[
Q_a\geq Q_{\text{aplicada}}
\]

## Longitudes obtenidas

| Pila | Longitud mínima |
|---|---:|
| Esquina | 12.77 m |
| Lateral | 13.02 m |
| Central | 13.21 m |

La pila central vuelve a controlar.

Se adopta una longitud común superior:

\[
\boxed{L=15\text{ m}}
\]

Esto deja cinco metros dentro del suelo 2.

---

# Paso 12: Revisar las pilas de 15 metros

## Esfuerzo en la punta

**Fórmula a usar:**

\[
q=(10)\gamma_{sat,1}+(5)\gamma_{sat,2}
\]

**Reemplazo:**

\[
q=(10)(1.8068)+(5)(1.9192)
\]

**Cálculo:**

\[
q=18.068+9.596
\]

\[
q=27.664\text{ t/m}^2
\]

**Resultado:**

\[
\boxed{q=27.664\text{ t/m}^2}
\]

## Resistencia unitaria por punta

**Fórmula a usar:**

\[
q_p=cN_c+qN_q
\]

**Reemplazo:**

\[
q_p=(6)(100)+(27.664)(60)
\]

**Cálculo:**

\[
q_p=600+1659.84
\]

\[
q_p=2259.84\text{ t/m}^2
\]

**Resultado:**

\[
\boxed{q_p=2259.84\text{ t/m}^2}
\]

---

# Paso 13: Capacidad de la pila de esquina

## Capacidad por punta

**Fórmula a usar:**

\[
Q_p=A_pq_p
\]

**Reemplazo:**

\[
Q_p=(0.3889\text{ m}^2)
(2259.84\text{ t/m}^2)
\]

**Cálculo:**

\[
Q_p=878.91\text{ t}
\]

## Capacidad por fuste

**Fórmula a usar:**

\[
Q_s=p[(10)(1.20)+(5)(2.40)]
\]

**Reemplazo:**

\[
Q_s=(2.2107\text{ m})
[12\text{ t/m}+12\text{ t/m}]
\]

**Cálculo:**

\[
Q_s=53.06\text{ t}
\]

## Capacidad última

\[
Q_u=878.91+53.06
\]

\[
Q_u=931.97\text{ t}
\]

## Capacidad admisible

\[
Q_a=\frac{931.97}{3}
\]

\[
\boxed{Q_a=310.66\text{ t}}
\]

## Verificación

\[
310.66\text{ t}>273.44\text{ t}
\]

La pila de esquina cumple.

---

# Paso 14: Capacidad de la pila lateral

## Capacidad por punta

\[
Q_p=(0.7778)(2259.84)
\]

\[
Q_p=1757.81\text{ t}
\]

## Capacidad por fuste

\[
Q_s=(3.1264)[12+12]
\]

\[
Q_s=75.03\text{ t}
\]

## Capacidad última

\[
Q_u=1757.81+75.03
\]

\[
Q_u=1832.84\text{ t}
\]

## Capacidad admisible

\[
Q_a=\frac{1832.84}{3}
\]

\[
\boxed{Q_a=610.95\text{ t}}
\]

## Verificación

\[
610.95\text{ t}>546.88\text{ t}
\]

La pila lateral cumple.

---

# Paso 15: Capacidad de la pila central

## Capacidad por punta

\[
Q_p=(1.5557)(2259.84)
\]

\[
Q_p=3515.63\text{ t}
\]

## Capacidad por fuste

\[
Q_s=(4.4215)[12+12]
\]

\[
Q_s=106.12\text{ t}
\]

## Capacidad última

\[
Q_u=3515.63+106.12
\]

\[
Q_u=3621.75\text{ t}
\]

## Capacidad admisible

\[
Q_a=\frac{3621.75}{3}
\]

\[
\boxed{Q_a=1207.25\text{ t}}
\]

## Verificación

\[
1207.25\text{ t}>1093.75\text{ t}
\]

La pila central cumple.

---

# Paso 16: Resumen corregido

| Pila | Diámetro | Longitud | Capacidad admisible | Carga | Cumple |
|---|---:|---:|---:|---:|---|
| Esquina | 0.704 m | 15 m | 310.66 t | 273.44 t | Sí |
| Lateral | 0.995 m | 15 m | 610.95 t | 546.88 t | Sí |
| Central | 1.407 m | 15 m | 1207.25 t | 1093.75 t | Sí |

## Resultado final corregido

La longitud de 40 metros ya no es necesaria.

Con los factores correctos, se adopta:

\[
\boxed{L=15\text{ m}}
\]

Las pilas atraviesan completamente el suelo 1.

Luego penetran cinco metros dentro del suelo 2.

Los asentamientos siguen pendientes por falta de \(V_p\) y \(V_s\).

**User:** como formulo el paso 11 pues la ecuacion muestremela

**Assistant:** ## Paso 11: Ecuación para calcular la longitud

Primero se plantea:

\[
Q_{adm}\geq Q_{\text{aplicada}}
\]

Para hallar la longitud mínima, se usa igualdad:

\[
Q_{adm}=Q_{\text{aplicada}}
\]

La capacidad admisible es:

\[
Q_{adm}=\frac{Q_p+Q_s}{FS}
\]

Con:

\[
FS=3
\]

---

## 1. Capacidad por punta

\[
Q_p=A_pq_p
\]

\[
q_p=c_2N_{c,2}+q(L)N_{q,2}
\]

El esfuerzo en la punta es:

\[
q(L)=10\gamma_{sat,1}+(L-10)\gamma_{sat,2}
\]

Sustituyendo:

\[
q(L)=10(1.8068)+(L-10)(1.9192)
\]

Para el suelo 2:

\[
c_2=6\text{ t/m}^2
\]

\[
N_{c,2}=100
\]

\[
N_{q,2}=60
\]

Entonces:

\[
Q_p=
A_p
\left[
6(100)+60\left(10(1.8068)+(L-10)(1.9192)\right)
\right]
\]

---

## 2. Capacidad por fuste

\[
Q_s=p\left[10f_1+(L-10)f_2\right]
\]

Con:

\[
f_1=1.20\text{ t/m}^2
\]

\[
f_2=2.40\text{ t/m}^2
\]

Entonces:

\[
Q_s=
p\left[
10(1.20)+(L-10)(2.40)
\right]
\]

---

## 3. Ecuación general de la longitud

\[
\boxed{
\frac{
A_p\left[
6(100)+60\left(10(1.8068)+(L-10)(1.9192)\right)
\right]
+
p\left[
10(1.20)+(L-10)(2.40)
\right]
}{3}
=
Q_{\text{aplicada}}
}
\]

La variable buscada es \(L\), medida en metros.

---

# Pila de esquina

Datos:

\[
A_p=0.3889\text{ m}^2
\]

\[
p=2.2107\text{ m}
\]

\[
Q_{\text{aplicada}}=273.4375\text{ t}
\]

## Reemplazo completo

\[
\frac{
0.3889
\left[
600+60\left(18.068+1.9192(L-10)\right)
\right]
+
2.2107
\left[
12+2.40(L-10)
\right]
}{3}
=
273.4375
\]

Al simplificar:

\[
\frac{180.60+50.09L}{3}=273.4375
\]

Multiplicando por \(3\):

\[
180.60+50.09L=820.3125
\]

Despejando:

\[
50.09L=820.3125-180.60
\]

\[
50.09L=639.7125
\]

\[
L=\frac{639.7125}{50.09}
\]

\[
\boxed{L=12.77\text{ m}}
\]

---

# Pila lateral

Datos:

\[
A_p=0.7778\text{ m}^2
\]

\[
p=3.1264\text{ m}
\]

\[
Q_{\text{aplicada}}=546.875\text{ t}
\]

## Ecuación

\[
\frac{
0.7778
\left[
600+60\left(18.068+1.9192(L-10)\right)
\right]
+
3.1264
\left[
12+2.40(L-10)
\right]
}{3}
=
546.875
\]

Al simplificar:

\[
\frac{376.74+97.07L}{3}=546.875
\]

Multiplicando por \(3\):

\[
376.74+97.07L=1640.625
\]

Despejando:

\[
L=\frac{1640.625-376.74}{97.07}
\]

\[
\boxed{L=13.02\text{ m}}
\]

---

# Pila central

Datos:

\[
A_p=1.5557\text{ m}^2
\]

\[
p=4.4215\text{ m}
\]

\[
Q_{\text{aplicada}}=1093.75\text{ t}
\]

## Ecuación

\[
\frac{
1.5557
\left[
600+60\left(18.068+1.9192(L-10)\right)
\right]
+
4.4215
\left[
12+2.40(L-10)
\right]
}{3}
=
1093.75
\]

Al simplificar:

\[
\frac{775.45+189.75L}{3}=1093.75
\]

Multiplicando por \(3\):

\[
775.45+189.75L=3281.25
\]

Despejando:

\[
L=\frac{3281.25-775.45}{189.75}
\]

\[
\boxed{L=13.21\text{ m}}
\]

---

## Longitud adoptada

La pila central exige la mayor longitud:

\[
L_{\min}=13.21\text{ m}
\]

Se redondea hacia arriba:

\[
\boxed{L_{\text{adoptada}}=15\text{ m}}
\]

Así, todas las pilas usan una longitud común segura.

**User:** me sale asi [ \boxed{ \frac{ A_p\left[ 6(100)+60\left(10(1.8068)+(L-10)(1.9192)\right) \right] + p\left[ 10(1.20)+(L-10)(2.40) \right] }{3} no logro visualizarlas ecuaciones

**Assistant:** No uses `\boxed`, `\frac` ni `\left`.

Escribe las ecuaciones así:

## Ecuación general

```text
q(L) = 10×1.8068 + (L−10)×1.9192

qp(L) = 6×100 + 60×q(L)

Qp(L) = Ap×qp(L)

Qs(L) = p×[10×1.20 + (L−10)×2.40]

Qadm(L) = [Qp(L) + Qs(L)] / 3
```

Para hallar la longitud mínima:

```text
Qadm(L) = Carga aplicada
```

## Pila de esquina

```text
Ap = 0.3889 m²
p = 2.2107 m
Carga aplicada = 273.4375 t
```

Ecuación completa:

```text
{
0.3889×[6×100 + 60×(10×1.8068 + (L−10)×1.9192)]
+
2.2107×[10×1.20 + (L−10)×2.40]
} / 3

= 273.4375
```

Ecuación simplificada:

```text
(180.60 + 50.09L) / 3 = 273.4375
```

Despeje:

```text
180.60 + 50.09L = 820.3125

50.09L = 820.3125 − 180.60

50.09L = 639.7125

L = 639.7125 / 50.09

L = 12.77 m
```

## Pila lateral

```text
{
0.7778×[6×100 + 60×(10×1.8068 + (L−10)×1.9192)]
+
3.1264×[10×1.20 + (L−10)×2.40]
} / 3

= 546.875
```

Simplificada:

```text
(376.74 + 97.07L) / 3 = 546.875

L = 13.02 m
```

## Pila central

```text
{
1.5557×[6×100 + 60×(10×1.8068 + (L−10)×1.9192)]
+
4.4215×[10×1.20 + (L−10)×2.40]
} / 3

= 1093.75
```

Simplificada:

```text
(775.45 + 189.75L) / 3 = 1093.75

L = 13.21 m
```

La longitud común adoptada es:

```text
L = 15 m
```

**User:** yo la formule asi (273.447*3)=(374.43+600+60(18.068+(L-10)*1.9192)+(pi(0.704)*(12+(L-10)*(2.40)))

**Assistant:** Tu planteamiento está cerca, pero tiene dos errores.

1. No debes sumar \(374.43\text{ t}\).
2. La resistencia de punta debe multiplicarse por \(A_p\).

El valor \(374.43\text{ t}\) corresponde al suelo 1.

Ahora la punta está en el suelo 2.

## Ecuación correcta

```text
273.4375×3 =

[π×(0.704)²/4]
×
[600 + 60×(18.068 + (L−10)×1.9192)]

+

[π×0.704]
×
[12 + (L−10)×2.40]
```

En una sola línea:

```text
273.4375×3 = [π(0.704)²/4]×[600+60(18.068+(L−10)1.9192)]
             +[π(0.704)]×[12+(L−10)2.40]
```

## Significado de cada parte

| Parte | Significado |
|---|---|
| \(273.4375×3\) | Capacidad última requerida |
| \(\pi D^2/4\) | Área de la punta |
| \(600\) | \(cN_c=6×100\) |
| \(60q\) | \(N_qq\) |
| \(\pi D\) | Perímetro de la pila |
| Segundo corchete | Resistencia por fuste |

## Cálculo

```text
Ap = π(0.704)²/4 = 0.38926 m²

p = π(0.704) = 2.21168 m
```

La ecuación queda:

```text
820.3125 = 0.38926×[600+60(18.068+(L−10)1.9192)]
           +2.21168×[12+(L−10)2.40]
```

Simplificando:

```text
820.3125 = 180.7619 + 50.1316L
```

Despejando:

```text
L = (820.3125−180.7619)/50.1316

L = 12.76 m
```

Resultado:

```text
Longitud mínima de esquina = 12.76 m
```

**User:** ahora vamos con los ejercicios del pdf "Taller Cimentaciones para estudiar para el examen final" empecemos con el ejercicio 1

**Assistant:** # Ejercicio N.° 1

> Se tiene una edificación de 5 pisos que será cimentada en losa.  
> La estructura tiene un peso estimado de 1.2 t/m², CM + CV.  
> Cohesión: 5 t/m².  
> Ángulo de fricción: 34 grados.  
> Suelo SM.  
> Relación de vacíos inicial: 1.3.  
> Relación de vacíos final: 0.81.  
> Cc = 0.25.  
> Pc = 6 t/m².  
> Cα = 0.002.  
> Peso unitario saturado: 1.8 t/m³.  
> Espesor del estrato: 40 m.  
>
> Se requiere calcular la excavación para compensación completa, capacidad de carga y asentamientos.

## Datos

| Dato | Valor |
|---|---:|
| Pisos | 5 |
| Carga por piso | 1.2 t/m² |
| Cohesión | 5 t/m² |
| Fricción | 34° |
| \(e_0\) | 1.30 |
| \(e_f\) | 0.81 |
| \(C_c\) | 0.25 |
| \(P_c\) | 6 t/m² |
| \(C_\alpha\) | 0.002 |
| \(\gamma_{sat}\) | 1.8 t/m³ |
| Espesor | 40 m |

El dibujo contiene cinco cuadrados de \(5\text{ m}\times5\text{ m}\).

---

# Paso 1: Calcular el área de la losa

**Fórmula a usar:**

```text
A = número de cuadrados × área de cada cuadrado
```

**Reemplazo:**

```text
A = 5 × (5 m × 5 m)
```

**Cálculo:**

```text
A = 5 × 25 m²
```

**Resultado:**

```text
A = 125 m²
```

---

# Paso 2: Calcular la carga del edificio

## Carga acumulada por metro cuadrado

**Fórmula a usar:**

```text
qestructura = carga por piso × número de pisos
```

**Reemplazo:**

```text
qestructura = 1.2 t/m² × 5
```

**Cálculo:**

```text
qestructura = 6 t/m²
```

**Resultado:**

```text
qestructura = 6 t/m²
```

## Carga total

**Fórmula a usar:**

```text
Q = qestructura × A
```

**Reemplazo:**

```text
Q = 6 t/m² × 125 m²
```

**Cálculo:**

```text
Q = 750 t
```

**Resultado:**

```text
Q = 750 t
```

---

# Paso 3: Calcular la excavación compensada

La compensación completa exige:

```text
Peso del suelo excavado = peso del edificio
```

Por unidad de área:

```text
γsat × Df = qestructura
```

## Despeje

```text
Df = qestructura / γsat
```

## Reemplazo

```text
Df = 6 t/m² / 1.8 t/m³
```

## Cálculo

```text
Df = 3.333 m
```

## Resultado

```text
Profundidad de excavación = 3.33 m
```

## Verificación mediante el peso excavado

**Volumen excavado:**

```text
V = 125 m² × 3.333 m

V = 416.63 m³
```

**Peso excavado:**

```text
Wexc = 416.63 m³ × 1.8 t/m³

Wexc = 750 t
```

Por tanto:

```text
Peso excavado = peso del edificio = 750 t
```

La compensación es del \(100\%\).

---

# Paso 4: Calcular la presión neta

**Fórmula a usar:**

```text
qnet = qestructura − γsat×Df
```

**Reemplazo:**

```text
qnet = 6 − (1.8×3.333)
```

**Cálculo:**

```text
qnet = 6 − 6
```

**Resultado:**

```text
qnet = 0 t/m²
```

Esta es la idea central de la compensación completa.

---

# Paso 5: Evaluar la capacidad de carga

La planta tiene forma de cruz.

Se revisa cada módulo de \(5\text{ m}\times5\text{ m}\).

```text
B = 5 m
L = 5 m
Df = 3.333 m
```

Se usa Meyerhof.

## Factores de capacidad

Para:

```text
φ = 34°
```

Las diapositivas muestran:

```text
Nc = 42.16
Nq = 29.44
Nγ = 31.15
```

## Coeficiente Kp

**Fórmula a usar:**

```text
Kp = tan²(45° + φ/2)
```

**Reemplazo:**

```text
Kp = tan²(45° + 34°/2)
```

**Cálculo:**

```text
Kp = tan²(62°)
```

**Resultado:**

```text
Kp = 3.537
```

---

# Paso 6: Calcular los factores de forma

## Factor \(s_c\)

```text
sc = 1 + 0.2×Kp×B/L
```

```text
sc = 1 + 0.2×3.537×5/5
```

```text
sc = 1.707
```

## Factores \(s_q\) y \(s_\gamma\)

```text
sq = sγ = 1 + 0.1×Kp×B/L
```

```text
sq = sγ = 1 + 0.1×3.537×5/5
```

```text
sq = sγ = 1.354
```

---

# Paso 7: Calcular los factores de profundidad

## Factor \(d_c\)

```text
dc = 1 + 0.2×√Kp×Df/B
```

```text
dc = 1 + 0.2×√3.537×3.333/5
```

```text
dc = 1.251
```

## Factores \(d_q\) y \(d_\gamma\)

```text
dq = dγ = 1 + 0.1×√Kp×Df/B
```

```text
dq = dγ = 1 + 0.1×√3.537×3.333/5
```

```text
dq = dγ = 1.125
```

---

# Paso 8: Calcular la sobrecarga en la base

**Fórmula a usar:**

```text
q = γsat×Df
```

**Reemplazo:**

```text
q = 1.8 t/m³ × 3.333 m
```

**Resultado:**

```text
q = 6 t/m²
```

---

# Paso 9: Calcular la capacidad última

**Fórmula de Meyerhof:**

```text
qu = c×Nc×sc×dc
   + q×Nq×sq×dq
   + 0.5×γsat×B×Nγ×sγ×dγ
```

## Primer término

```text
c×Nc×sc×dc
```

```text
= 5×42.16×1.707×1.251
```

```text
= 450.18 t/m²
```

## Segundo término

```text
q×Nq×sq×dq
```

```text
= 6×29.44×1.354×1.125
```

```text
= 269.10 t/m²
```

## Tercer término

```text
0.5×γsat×B×Nγ×sγ×dγ
```

```text
= 0.5×1.8×5×31.15×1.354×1.125
```

```text
= 213.55 t/m²
```

## Suma

```text
qu = 450.18 + 269.10 + 213.55
```

**Resultado:**

```text
qu = 932.83 t/m²
```

---

# Paso 10: Calcular la capacidad admisible

**Fórmula a usar:**

```text
qadm = qu / FS
```

Se usa:

```text
FS = 3
```

**Reemplazo:**

```text
qadm = 932.83 / 3
```

**Cálculo:**

```text
qadm = 310.94 t/m²
```

## Verificación

```text
qadm > qestructura
```

```text
310.94 t/m² > 6 t/m²
```

**Resultado:**

```text
La capacidad de carga cumple.
```

---

# Paso 11: Asentamiento elástico

La imagen adicional permite calcular \(E\) y \(\nu\).

Sin embargo, no se entregan \(V_p\) ni \(V_s\).

En compensación completa:

```text
qnet = 0 t/m²
```

El asentamiento elástico depende de la presión neta.

Por tanto, en el modelo ideal:

```text
Asentamiento elástico ≈ 0
```

Este resultado cambia si se incluye el peso de la losa.

---

# Paso 12: Consolidación primaria

La fórmula completa no aparece en los archivos.

Esta es una fórmula usual externa de consolidación:

```text
Sc = [Cc×H/(1+e0)] × log10[(σ'0+Δσ)/σ'0]
```

Para compensación completa:

```text
Δσ = qnet = 0
```

Entonces:

```text
log10[(σ'0+0)/σ'0] = log10(1)
```

```text
log10(1) = 0
```

**Resultado ideal:**

```text
Sc = 0 m
```

Los valores \(C_c\) y \(P_c\) no cambian este resultado.

La causa es que no existe aumento neto de esfuerzo.

---

# Paso 13: Consolidación secundaria

Esta fórmula tampoco aparece en los archivos.

Se identifica como fórmula usual externa:

```text
Ss = [Cα×Hc/(1+ef)] × log10(t2/t1)
```

## Espesor restante del suelo

```text
Hc = 40 m − 3.333 m
```

```text
Hc = 36.667 m
```

## Tiempos

```text
t1 = 1 año
t2 = 10 años
```

## Reemplazo

```text
Ss = [0.002×36.667/(1+0.81)] × log10(10/1)
```

```text
Ss = [0.073334/1.81] × 1
```

## Cálculo

```text
Ss = 0.0405 m
```

Conversión:

```text
Ss = 4.05 cm
```

**Resultado:**

```text
Asentamiento secundario entre 1 y 10 años = 4.05 cm
```

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Área de la losa | 125 m² |
| Carga total | 750 t |
| Excavación compensada | 3.33 m |
| Presión neta | 0 t/m² |
| Capacidad última | 932.83 t/m² |
| Capacidad admisible | 310.94 t/m² |
| Presión aplicada | 6 t/m² |
| Asentamiento elástico ideal | 0 |
| Consolidación primaria ideal | 0 |
| Consolidación secundaria | 4.05 cm |

## Verificación

```text
Peso excavado = 750 t

Peso del edificio = 750 t
```

La compensación es completa.

La capacidad admisible supera ampliamente la carga aplicada.

El resultado supone que \(1.2\text{ t/m}^2\) incluye toda la carga muerta.

**User:** ![image](C:/Users/mateo/.kiro/crew/uploads/3c2ac0768b2a4198ab16572c9c388402_pasted-image-20261208-162317609.png)

venga pero no quiero que salga asi , quiero que salga normla sin cuadro de texto

**Assistant:** Entendido. Desde ahora saldrán así:

**Fórmula a usar:**

A = número de cuadrados × área de cada cuadrado

**Reemplazo:**

A = 5 × (5 m × 5 m)

**Cálculo:**

A = 5 × 25 m²

**Resultado:**

A = 125 m²

No volveré a poner ecuaciones dentro de cuadros de texto.

**User:** haga todo el ejercicio sin esos cuadros de texto nuevamente

**Assistant:** # Ejercicio N.° 1

## Enunciado

Se tiene una edificación de 5 pisos cimentada en losa.

La estructura pesa 1.2 t/m² por piso, incluyendo CM + CV.

Los datos del suelo son:

- Cohesión: 5 t/m².
- Ángulo de fricción: 34°.
- Clasificación: SM.
- Relación de vacíos inicial: 1.30.
- Relación de vacíos final: 0.81.
- Índice de compresión Cc: 0.25.
- Presión de preconsolidación Pc: 6 t/m².
- Índice secundario Cα: 0.002.
- Peso unitario saturado: 1.8 t/m³.
- Espesor del estrato: 40 m.

Se requiere:

- Proponer la excavación para compensación completa.
- Evaluar la capacidad de carga.
- Evaluar el asentamiento elástico.
- Evaluar la consolidación primaria.
- Evaluar la consolidación secundaria entre 1 y 10 años.

---

# Datos

| Dato | Valor |
|---|---:|
| Número de pisos | 5 |
| Carga por piso | 1.2 t/m² |
| Cohesión | 5 t/m² |
| Ángulo de fricción | 34° |
| e₀ | 1.30 |
| ef | 0.81 |
| Cc | 0.25 |
| Pc | 6 t/m² |
| Cα | 0.002 |
| γsat | 1.8 t/m³ |
| Espesor del suelo | 40 m |

El dibujo contiene cinco cuadrados de 5 m × 5 m.

---

# Paso 1: Calcular el área de la losa

**Fórmula a usar:**

A = número de cuadrados × área de cada cuadrado

**Reemplazo:**

A = 5 × (5 m × 5 m)

**Cálculo:**

A = 5 × 25 m²

**Resultado:**

A = 125 m²

---

# Paso 2: Calcular la carga del edificio

## Carga acumulada por metro cuadrado

**Fórmula a usar:**

qestructura = carga por piso × número de pisos

**Reemplazo:**

qestructura = 1.2 t/m² × 5

**Cálculo:**

qestructura = 6 t/m²

**Resultado:**

qestructura = 6 t/m²

## Carga total del edificio

**Fórmula a usar:**

Q = qestructura × A

**Reemplazo:**

Q = 6 t/m² × 125 m²

**Cálculo:**

Q = 750 t

**Resultado:**

Q = 750 t

---

# Paso 3: Calcular la profundidad de compensación

Para tener compensación completa:

Peso del suelo excavado = peso del edificio

Por cada metro cuadrado:

γsat × Df = qestructura

## Despeje

Df = qestructura ÷ γsat

## Reemplazo

Df = 6 t/m² ÷ 1.8 t/m³

## Cálculo

Df = 3.333 m

## Resultado

Df = 3.33 m

Se propone excavar 3.33 metros.

---

# Paso 4: Verificar la compensación

## Volumen excavado

**Fórmula a usar:**

V = A × Df

**Reemplazo:**

V = 125 m² × 3.333 m

**Cálculo:**

V = 416.63 m³

## Peso del suelo excavado

**Fórmula a usar:**

Wexc = V × γsat

**Reemplazo:**

Wexc = 416.63 m³ × 1.8 t/m³

**Cálculo:**

Wexc = 750 t

## Verificación

Peso excavado = 750 t

Peso del edificio = 750 t

**Resultado:**

La compensación es del 100 %.

---

# Paso 5: Calcular la presión neta

**Fórmula a usar:**

qnet = qestructura − γsat × Df

**Reemplazo:**

qnet = 6 t/m² − (1.8 t/m³ × 3.333 m)

**Cálculo:**

qnet = 6 t/m² − 6 t/m²

**Resultado:**

qnet = 0 t/m²

La construcción no aumenta idealmente el esfuerzo del suelo.

---

# Paso 6: Elegir las dimensiones para capacidad

La losa tiene forma de cruz.

Se revisa cada módulo cuadrado del dibujo.

B = 5 m

L = 5 m

Df = 3.333 m

Se emplea la teoría de Meyerhof.

---

# Paso 7: Obtener los factores de capacidad

Para un ángulo de fricción de 34°, las diapositivas muestran:

Nc = 42.16

Nq = 29.44

Nγ = 31.15

---

# Paso 8: Calcular Kp

**Fórmula a usar:**

Kp = tan²(45° + φ/2)

**Reemplazo:**

Kp = tan²(45° + 34°/2)

**Cálculo:**

Kp = tan²(62°)

**Resultado:**

Kp = 3.537

---

# Paso 9: Calcular los factores de forma

## Factor sc

**Fórmula a usar:**

sc = 1 + 0.2 × Kp × B/L

**Reemplazo:**

sc = 1 + 0.2 × 3.537 × 5/5

**Cálculo:**

sc = 1 + 0.707

**Resultado:**

sc = 1.707

## Factores sq y sγ

**Fórmula a usar:**

sq = sγ = 1 + 0.1 × Kp × B/L

**Reemplazo:**

sq = sγ = 1 + 0.1 × 3.537 × 5/5

**Cálculo:**

sq = sγ = 1 + 0.354

**Resultado:**

sq = sγ = 1.354

---

# Paso 10: Calcular los factores de profundidad

## Factor dc

**Fórmula a usar:**

dc = 1 + 0.2 × √Kp × Df/B

**Reemplazo:**

dc = 1 + 0.2 × √3.537 × 3.333/5

**Cálculo:**

dc = 1 + 0.251

**Resultado:**

dc = 1.251

## Factores dq y dγ

**Fórmula a usar:**

dq = dγ = 1 + 0.1 × √Kp × Df/B

**Reemplazo:**

dq = dγ = 1 + 0.1 × √3.537 × 3.333/5

**Cálculo:**

dq = dγ = 1 + 0.125

**Resultado:**

dq = dγ = 1.125

---

# Paso 11: Calcular la sobrecarga en la base

**Fórmula a usar:**

q = γsat × Df

**Reemplazo:**

q = 1.8 t/m³ × 3.333 m

**Cálculo:**

q = 6 t/m²

**Resultado:**

q = 6 t/m²

---

# Paso 12: Calcular la capacidad última

**Fórmula de Meyerhof:**

qu = c × Nc × sc × dc  
+ q × Nq × sq × dq  
+ 0.5 × γsat × B × Nγ × sγ × dγ

## Aporte de la cohesión

**Fórmula a usar:**

qu,c = c × Nc × sc × dc

**Reemplazo:**

qu,c = 5 × 42.16 × 1.707 × 1.251

**Cálculo:**

qu,c = 450.18 t/m²

## Aporte de la sobrecarga

**Fórmula a usar:**

qu,q = q × Nq × sq × dq

**Reemplazo:**

qu,q = 6 × 29.44 × 1.354 × 1.125

**Cálculo:**

qu,q = 269.10 t/m²

## Aporte del peso del suelo

**Fórmula a usar:**

qu,γ = 0.5 × γsat × B × Nγ × sγ × dγ

**Reemplazo:**

qu,γ = 0.5 × 1.8 × 5 × 31.15 × 1.354 × 1.125

**Cálculo:**

qu,γ = 213.55 t/m²

## Capacidad última total

**Fórmula a usar:**

qu = qu,c + qu,q + qu,γ

**Reemplazo:**

qu = 450.18 + 269.10 + 213.55

**Cálculo:**

qu = 932.83 t/m²

**Resultado:**

qu = 932.83 t/m²

---

# Paso 13: Calcular la capacidad admisible

**Fórmula a usar:**

qadm = qu ÷ FS

Se usa:

FS = 3

**Reemplazo:**

qadm = 932.83 t/m² ÷ 3

**Cálculo:**

qadm = 310.94 t/m²

**Resultado:**

qadm = 310.94 t/m²

## Verificación

Presión admisible = 310.94 t/m²

Presión aplicada = 6 t/m²

310.94 t/m² > 6 t/m²

La losa cumple por capacidad de carga.

---

# Paso 14: Calcular el asentamiento elástico

La imagen adicional presenta:

E = 2 × γsat × Vs² × (1 + ν) ÷ g

ν = (Vp² − 2Vs²) ÷ [2(Vp² − Vs²)]

No se entregan valores de Vp ni Vs.

Sin embargo, la presión neta es:

qnet = 0 t/m²

El asentamiento elástico depende de la presión neta.

Bajo compensación completa ideal:

**Resultado:**

Se ≈ 0 m

Esto supone que la carga dada incluye todo el peso muerto.

---

# Paso 15: Calcular la consolidación primaria

La siguiente fórmula no aparece en los archivos.

Es una fórmula usual de consolidación:

Sc = [Cc × Hc ÷ (1 + e₀)]  
× log₁₀[(σ′₀ + Δσ) ÷ σ′₀]

Para la compensación completa:

Δσ = qnet = 0 t/m²

Entonces:

(σ′₀ + Δσ) ÷ σ′₀ = 1

log₁₀(1) = 0

Por tanto:

Sc = 0 m

**Resultado:**

El asentamiento primario ideal es cero.

Cc y Pc no cambian este resultado.

No existe aumento neto del esfuerzo vertical.

---

# Paso 16: Calcular la consolidación secundaria

La siguiente fórmula tampoco aparece en los archivos.

Es una fórmula usual de consolidación secundaria:

Ss = [Cα × Hc ÷ (1 + ef)] × log₁₀(t₂/t₁)

## Espesor restante del suelo

**Fórmula a usar:**

Hc = H − Df

**Reemplazo:**

Hc = 40 m − 3.333 m

**Cálculo:**

Hc = 36.667 m

## Tiempos

t₁ = 1 año

t₂ = 10 años

## Reemplazo

Ss = [0.002 × 36.667 m ÷ (1 + 0.81)]  
× log₁₀(10/1)

## Cálculo del tiempo

log₁₀(10/1) = 1

## Cálculo del asentamiento

Ss = 0.073334 m ÷ 1.81

Ss = 0.0405 m

## Conversión

Ss = 4.05 cm

**Resultado:**

El asentamiento secundario entre 1 y 10 años es 4.05 cm.

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Área de la losa | 125 m² |
| Carga total | 750 t |
| Excavación compensada | 3.33 m |
| Volumen excavado | 416.63 m³ |
| Presión neta | 0 t/m² |
| Capacidad última | 932.83 t/m² |
| Capacidad admisible | 310.94 t/m² |
| Presión aplicada | 6 t/m² |
| Asentamiento elástico ideal | 0 m |
| Consolidación primaria ideal | 0 m |
| Consolidación secundaria | 4.05 cm |

# Verificación final

Peso del suelo excavado = 750 t

Peso del edificio = 750 t

La compensación es completa.

La capacidad admisible supera la presión aplicada.

El resultado supone que 1.2 t/m² incluye toda la carga muerta.

**User:** /usage

**Assistant:** 💳 Credits: 113.96 of 1,000 used (11.4%) on KIRO STUDENT.
- Resets: 2027-01-01

**User:** haz nuevamente el ejercicio pero usando el metodo 2 a 1 y usando simpson y el estrato es muy grande ten en cuenta esto al momento de usar esfuerzo1+4esfuerzo2+esfuerzo3/6 donde el esfuerzo 3 va hasta el profe dijo que normalmente s ehace hasta que la carga llega al 10% es decir que quizas el bulbo de presion no llegue hasta el fondo si no hasta el 10% de la carga eso queda mas o menos a 2 o 3 veces la base de la losa

**Assistant:** # Ejercicio N.° 1 corregido

## Enunciado

Una edificación de cinco pisos será cimentada sobre una losa.

Cada piso aplica una carga de \(1.2\ \text{t/m}^2\).

Se pide calcular:

- Excavación para compensación completa.
- Capacidad de carga.
- Asentamiento elástico.
- Consolidación primaria.
- Consolidación secundaria entre uno y diez años.

## Datos

| Dato | Valor |
|---|---:|
| Número de pisos | 5 |
| Carga por piso | \(1.2\ \text{t/m}^2\) |
| Cohesión \(c\) | \(5\ \text{t/m}^2\) |
| Fricción \(\phi\) | \(34^\circ\) |
| Relación inicial \(e_0\) | 1.30 |
| Relación final \(e_f\) | 0.81 |
| Índice \(C_c\) | 0.25 |
| Presión \(P_c\) | \(6\ \text{t/m}^2\) |
| Índice \(C_\alpha\) | 0.002 |
| Peso saturado \(\gamma_{sat}\) | \(1.8\ \text{t/m}^3\) |
| Espesor total | \(40\ \text{m}\) |

La losa contiene cinco cuadrados de \(5\ \text{m}\times5\ \text{m}\).

---

# Paso 1: Área de la losa

**Fórmula a usar:**

\[
A=5(5\ \text{m})(5\ \text{m})
\]

**Cálculo:**

\[
A=5(25\ \text{m}^2)
\]

**Resultado:**

\[
A=125\ \text{m}^2
\]

---

# Paso 2: Carga de la edificación

**Fórmula a usar:**

\[
q=1.2\ \text{t/m}^2\times5
\]

**Resultado:**

\[
q=6\ \text{t/m}^2
\]

La carga total es:

\[
Q=qA
\]

**Reemplazo:**

\[
Q=(6\ \text{t/m}^2)(125\ \text{m}^2)
\]

**Resultado:**

\[
Q=750\ \text{t}
\]

---

# Paso 3: Excavación para compensación completa

La tierra excavada debe pesar \(750\ \text{t}\).

**Fórmula a usar:**

\[
\gamma_{sat}D_f=q
\]

**Despeje:**

\[
D_f=\frac{q}{\gamma_{sat}}
\]

**Reemplazo:**

\[
D_f=\frac{6\ \text{t/m}^2}{1.8\ \text{t/m}^3}
\]

**Resultado:**

\[
D_f=3.33\ \text{m}
\]

## Verificación

\[
V=A D_f
\]

\[
V=(125\ \text{m}^2)(3.33\ \text{m})
\]

\[
V=416.67\ \text{m}^3
\]

El peso excavado es:

\[
W_{exc}=V\gamma_{sat}
\]

\[
W_{exc}=(416.67\ \text{m}^3)(1.8\ \text{t/m}^3)
\]

\[
W_{exc}=750\ \text{t}
\]

Por tanto:

\[
W_{exc}=Q=750\ \text{t}
\]

La compensación es completa.

---

# Paso 4: Losa cuadrada equivalente

El método \(2:1\) necesita una base rectangular.

Usaremos un cuadrado con la misma área.

\[
B_{eq}=L_{eq}=\sqrt{A}
\]

\[
B_{eq}=L_{eq}=\sqrt{125\ \text{m}^2}
\]

\[
B_{eq}=L_{eq}=11.18\ \text{m}
\]

Esta medida representa la losa completa.

---

# Paso 5: Capacidad de carga

Para \(\phi=34^\circ\):

\[
N_c=42.16
\]

\[
N_q=29.44
\]

\[
N_\gamma=31.15
\]

## Coeficiente \(K_p\)

\[
K_p=\tan^2\left(45^\circ+\frac{\phi}{2}\right)
\]

\[
K_p=\tan^2(62^\circ)
\]

\[
K_p=3.537
\]

## Factores de forma

\[
s_c=1+0.2K_p\frac{B}{L}
\]

Como \(B=L\):

\[
s_c=1+0.2(3.537)
\]

\[
s_c=1.707
\]

\[
s_q=s_\gamma=1+0.1K_p\frac{B}{L}
\]

\[
s_q=s_\gamma=1+0.1(3.537)
\]

\[
s_q=s_\gamma=1.354
\]

## Factores de profundidad

\[
d_c=1+0.2\sqrt{K_p}\frac{D_f}{B}
\]

\[
d_c=1+0.2\sqrt{3.537}\frac{3.33}{11.18}
\]

\[
d_c=1.112
\]

\[
d_q=d_\gamma
=1+0.1\sqrt{K_p}\frac{D_f}{B}
\]

\[
d_q=d_\gamma=1.056
\]

## Sobrecarga en la base

\[
q_0=\gamma_{sat}D_f
\]

\[
q_0=(1.8\ \text{t/m}^3)(3.33\ \text{m})
\]

\[
q_0=6\ \text{t/m}^2
\]

## Capacidad última

\[
q_u=cN_cs_cd_c
+q_0N_qs_qd_q
+\frac{1}{2}\gamma_{sat}BN_\gamma s_\gamma d_\gamma
\]

### Aporte de cohesión

\[
q_{u,c}=5(42.16)(1.707)(1.112)
\]

\[
q_{u,c}=400.28\ \text{t/m}^2
\]

### Aporte de sobrecarga

\[
q_{u,q}=6(29.44)(1.354)(1.056)
\]

\[
q_{u,q}=252.53\ \text{t/m}^2
\]

### Aporte del peso del suelo

\[
q_{u,\gamma}
=\frac{1}{2}(1.8)(11.18)(31.15)(1.354)(1.056)
\]

\[
q_{u,\gamma}=448.10\ \text{t/m}^2
\]

### Suma

\[
q_u=400.28+252.53+448.10
\]

\[
q_u=1100.91\ \text{t/m}^2
\]

## Capacidad admisible

Usamos \(FS=3\).

\[
q_{adm}=\frac{q_u}{FS}
\]

\[
q_{adm}=\frac{1100.91}{3}
\]

\[
q_{adm}=366.97\ \text{t/m}^2
\]

## Verificación

\[
366.97\ \text{t/m}^2>6\ \text{t/m}^2
\]

La losa cumple por capacidad de carga.

---

# Paso 6: Método \(2:1\)

El esfuerzo a una profundidad \(z\) es:

\[
\Delta\sigma_z
=
\frac{Q}{(B+z)(L+z)}
\]

Como la losa equivalente es cuadrada:

\[
\Delta\sigma_z
=
\frac{750}{(11.18+z)^2}
\]

La profundidad se mide desde la base.

---

# Paso 7: Profundidad del bulbo al 10 %

El esfuerzo inicial es:

\[
\Delta\sigma_1=6\ \text{t/m}^2
\]

El \(10\%\) corresponde a:

\[
\Delta\sigma_3=0.10(6)
\]

\[
\Delta\sigma_3=0.60\ \text{t/m}^2
\]

Ahora igualamos:

\[
0.60=\frac{750}{(11.18+z_3)^2}
\]

Multiplicando:

\[
0.60(11.18+z_3)^2=750
\]

\[
(11.18+z_3)^2=1250
\]

\[
11.18+z_3=\sqrt{1250}
\]

\[
11.18+z_3=35.36
\]

\[
z_3=35.36-11.18
\]

\[
z_3=24.18\ \text{m}
\]

El bulbo tiene una profundidad aproximada de:

\[
z_3=2.16B
\]

Esto coincide con el rango de \(2B\) a \(3B\).

---

# Paso 8: Verificar el fondo del estrato

La tierra restante bajo la losa mide:

\[
H_{disponible}=40-3.33
\]

\[
H_{disponible}=36.67\ \text{m}
\]

El bulbo llega solamente hasta:

\[
H=24.18\ \text{m}
\]

Por tanto:

\[
24.18\ \text{m}<36.67\ \text{m}
\]

El bulbo no llega al fondo del estrato.

No debemos usar los \(36.67\ \text{m}\) completos.

---

# Paso 9: Esfuerzos para Simpson

## Esfuerzo superior

En la base:

\[
z_1=0
\]

\[
\Delta\sigma_1
=
\frac{750}{(11.18+0)^2}
\]

\[
\Delta\sigma_1=6.00\ \text{t/m}^2
\]

## Esfuerzo central

La mitad del bulbo es:

\[
z_2=\frac{24.18}{2}
\]

\[
z_2=12.09\ \text{m}
\]

Entonces:

\[
\Delta\sigma_2
=
\frac{750}{(11.18+12.09)^2}
\]

\[
\Delta\sigma_2
=
\frac{750}{23.27^2}
\]

\[
\Delta\sigma_2=1.385\ \text{t/m}^2
\]

## Esfuerzo inferior

En el final del bulbo:

\[
z_3=24.18\ \text{m}
\]

\[
\Delta\sigma_3=0.60\ \text{t/m}^2
\]

---

# Paso 10: Esfuerzo promedio con Simpson

**Fórmula a usar:**

\[
\Delta\sigma_{prom}
=
\frac{
\Delta\sigma_1
+4\Delta\sigma_2
+\Delta\sigma_3
}{6}
\]

**Reemplazo:**

\[
\Delta\sigma_{prom}
=
\frac{
6.00+4(1.385)+0.60
}{6}
\]

**Cálculo:**

\[
\Delta\sigma_{prom}
=
\frac{12.14}{6}
\]

**Resultado:**

\[
\Delta\sigma_{prom}=2.024\ \text{t/m}^2
\]

---

# Paso 11: Esfuerzo inicial en el centro

El centro del bulbo está bajo el terreno original.

Su profundidad es:

\[
z_c=D_f+\frac{H}{2}
\]

\[
z_c=3.33+\frac{24.18}{2}
\]

\[
z_c=15.42\ \text{m}
\]

Usamos el peso saturado indicado.

\[
\sigma_0=\gamma_{sat}z_c
\]

\[
\sigma_0=(1.8\ \text{t/m}^3)(15.42\ \text{m})
\]

\[
\sigma_0=27.76\ \text{t/m}^2
\]

La presión dada es:

\[
P_c=6\ \text{t/m}^2
\]

Se obtiene:

\[
\sigma_0>P_c
\]

Por eso usamos \(C_c\) en este cálculo.

---

# Paso 12: Consolidación primaria

**Fórmula a usar:**

\[
S_c
=
\frac{C_cH}{1+e_0}
\log_{10}
\left(
\frac{\sigma_0+\Delta\sigma_{prom}}{\sigma_0}
\right)
\]

**Reemplazo:**

\[
S_c
=
\frac{(0.25)(24.18)}{1+1.30}
\log_{10}
\left(
\frac{27.76+2.024}{27.76}
\right)
\]

\[
S_c
=
\frac{6.045}{2.30}
\log_{10}(1.0729)
\]

\[
S_c=(2.628)(0.03056)
\]

\[
S_c=0.0803\ \text{m}
\]

**Resultado:**

\[
S_c=8.03\ \text{cm}
\]

---

# Paso 13: Consolidación secundaria

**Fórmula a usar:**

\[
S_s
=
\frac{C_\alpha H}{1+e_f}
\log_{10}
\left(\frac{t_2}{t_1}\right)
\]

Los tiempos son:

\[
t_1=1\ \text{año}
\]

\[
t_2=10\ \text{años}
\]

**Reemplazo:**

\[
S_s
=
\frac{(0.002)(24.18)}{1+0.81}
\log_{10}
\left(\frac{10}{1}\right)
\]

Como:

\[
\log_{10}(10)=1
\]

Entonces:

\[
S_s=\frac{0.04836}{1.81}
\]

\[
S_s=0.0267\ \text{m}
\]

**Resultado:**

\[
S_s=2.67\ \text{cm}
\]

---

# Paso 14: Asentamiento elástico

Las fórmulas entregadas requieren \(V_p\) y \(V_s\).

\[
E=
\frac{2\gamma_{sat}V_s^2(1+\nu)}{g}
\]

\[
\nu=
\frac{V_p^2-2V_s^2}
{2(V_p^2-V_s^2)}
\]

**Falta este dato: \(V_p\) y \(V_s\).**

No se debe inventar el módulo \(E\).

Por eso falta el asentamiento elástico numérico.

---

# Paso 15: Asentamiento conocido

\[
S_{conocido}=S_c+S_s
\]

\[
S_{conocido}=8.03+2.67
\]

\[
S_{conocido}=10.70\ \text{cm}
\]

El asentamiento total sería:

\[
S_T=S_e+8.03+2.67
\]

\[
S_T=S_e+10.70\ \text{cm}
\]

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Área de la losa | \(125\ \text{m}^2\) |
| Carga total | \(750\ \text{t}\) |
| Excavación | \(3.33\ \text{m}\) |
| Base equivalente | \(11.18\ \text{m}\) |
| Capacidad última | \(1100.91\ \text{t/m}^2\) |
| Capacidad admisible | \(366.97\ \text{t/m}^2\) |
| Profundidad del bulbo | \(24.18\ \text{m}\) |
| Relación del bulbo | \(2.16B\) |
| Esfuerzo superior | \(6.00\ \text{t/m}^2\) |
| Esfuerzo central | \(1.385\ \text{t/m}^2\) |
| Esfuerzo inferior | \(0.60\ \text{t/m}^2\) |
| Esfuerzo promedio | \(2.024\ \text{t/m}^2\) |
| Consolidación primaria | \(8.03\ \text{cm}\) |
| Consolidación secundaria | \(2.67\ \text{cm}\) |
| Asentamiento conocido | \(10.70\ \text{cm}\) |
| Asentamiento elástico | Faltan \(V_p\) y \(V_s\) |

## Nota sobre la compensación

La compensación completa produce:

\[
q_{neta}=6-1.8(3.33)
\]

\[
q_{neta}=0\ \text{t/m}^2
\]

El cálculo \(2:1\) anterior usa la carga bruta.

Este criterio permite estudiar el bulbo pedido.

Con presión neta, el asentamiento adicional ideal sería cero.

**User:** por que uso meyerhof y no terzaghi?

**Assistant:** Usé **Meyerhof** por estas dos correcciones:

\[
\text{Forma de la losa} \rightarrow s_c,\ s_q,\ s_\gamma
\]

\[
\text{Profundidad} \rightarrow d_c,\ d_q,\ d_\gamma
\]

En este ejercicio:

\[
D_f=3.33\ \text{m}
\]

\[
B=11.18\ \text{m}
\]

\[
\frac{D_f}{B}=0.30
\]

La profundidad afecta la capacidad y conviene incluirla.

## Diferencia principal

| Método | Forma | Profundidad |
|---|---|---|
| Terzaghi | Corrección sencilla | No incluye factores propios |
| Meyerhof | Incluye factores | Incluye factores |

La fórmula de Meyerhof usada fue:

\[
q_u=cN_cs_cd_c+qN_qs_qd_q+
\frac{1}{2}\gamma BN_\gamma s_\gamma d_\gamma
\]

Terzaghi usaría una expresión más sencilla:

\[
q_u=cN_c+qN_q+\frac{1}{2}\gamma BN_\gamma
\]

**Conclusión:** Meyerhof representa mejor esta losa profunda y cuadrada.

Terzaghi también puede usarse si el profesor lo exige.

**User:** hazlo con terzaghi

**Assistant:** # Paso 5: Capacidad de carga con Terzaghi

La losa tiene un área irregular de:

\[
A=125\ \text{m}^2
\]

Usamos una losa cuadrada equivalente:

\[
B=L=\sqrt{125\ \text{m}^2}
\]

\[
B=L=11.18\ \text{m}
\]

La cimentación equivalente es cuadrada.

## Datos

| Dato | Valor |
|---|---:|
| \(B\) | \(11.18\ \text{m}\) |
| \(c\) | \(5\ \text{t/m}^2\) |
| \(\phi\) | \(34^\circ\) |
| \(\gamma_{sat}\) | \(1.8\ \text{t/m}^3\) |
| \(D_f\) | \(3.33\ \text{m}\) |
| \(N_c\) | 42.16 |
| \(N_q\) | 29.44 |
| \(N_\gamma\) | 31.15 |
| \(FS\) | 3 |

---

## Paso 5.1: Sobrecarga en la base

**Fórmula a usar:**

\[
q=\gamma_{sat}D_f
\]

**Reemplazo:**

\[
q=(1.8\ \text{t/m}^3)(3.33\ \text{m})
\]

**Resultado:**

\[
q=6\ \text{t/m}^2
\]

---

## Paso 5.2: Fórmula de Terzaghi

Para una cimentación cuadrada:

\[
q_u=1.3cN_c+qN_q+0.4\gamma_{sat}BN_\gamma
\]

Los valores \(1.3\) y \(0.4\) corrigen la forma cuadrada.

---

## Paso 5.3: Aporte de la cohesión

**Fórmula a usar:**

\[
q_{u,c}=1.3cN_c
\]

**Reemplazo:**

\[
q_{u,c}=1.3(5)(42.16)
\]

**Cálculo:**

\[
q_{u,c}=274.04\ \text{t/m}^2
\]

---

## Paso 5.4: Aporte de la sobrecarga

**Fórmula a usar:**

\[
q_{u,q}=qN_q
\]

**Reemplazo:**

\[
q_{u,q}=(6)(29.44)
\]

**Cálculo:**

\[
q_{u,q}=176.64\ \text{t/m}^2
\]

---

## Paso 5.5: Aporte del peso del suelo

**Fórmula a usar:**

\[
q_{u,\gamma}=0.4\gamma_{sat}BN_\gamma
\]

**Reemplazo:**

\[
q_{u,\gamma}
=0.4(1.8)(11.18)(31.15)
\]

**Cálculo:**

\[
q_{u,\gamma}=250.75\ \text{t/m}^2
\]

---

## Paso 5.6: Capacidad última

**Fórmula a usar:**

\[
q_u=q_{u,c}+q_{u,q}+q_{u,\gamma}
\]

**Reemplazo:**

\[
q_u=274.04+176.64+250.75
\]

**Cálculo:**

\[
q_u=701.43\ \text{t/m}^2
\]

**Resultado:**

\[
\boxed{q_u=701.43\ \text{t/m}^2}
\]

---

## Paso 5.7: Capacidad admisible

**Fórmula a usar:**

\[
q_{adm}=\frac{q_u}{FS}
\]

**Reemplazo:**

\[
q_{adm}=\frac{701.43\ \text{t/m}^2}{3}
\]

**Cálculo:**

\[
q_{adm}=233.81\ \text{t/m}^2
\]

**Resultado:**

\[
\boxed{q_{adm}=233.81\ \text{t/m}^2}
\]

---

## Paso 5.8: Verificación

La presión aplicada es:

\[
q_{aplicada}=6\ \text{t/m}^2
\]

La capacidad admisible es:

\[
q_{adm}=233.81\ \text{t/m}^2
\]

Entonces:

\[
233.81\ \text{t/m}^2>6\ \text{t/m}^2
\]

La losa cumple por capacidad de carga.

## Resultado corregido

| Resultado | Terzaghi |
|---|---:|
| Capacidad última | \(701.43\ \text{t/m}^2\) |
| Capacidad admisible | \(233.81\ \text{t/m}^2\) |
| Presión aplicada | \(6\ \text{t/m}^2\) |
| Verificación | Cumple |

Los demás cálculos permanecen iguales.

El método \(2:1\) y Simpson no cambian.

**User:** haz el resto del ejercicio con base a lo anterior

**Assistant:** # Continuación del ejercicio

La capacidad admisible con Terzaghi fue:

\[
q_{adm}=233.81\ \text{t/m}^2
\]

La losa cumple por capacidad de carga.

Ahora calculamos los asentamientos pedidos.

Usaremos la carga bruta para construir el bulbo solicitado.

---

# Paso 6: Losa cuadrada equivalente

El área real es:

\[
A=125\ \text{m}^2
\]

La base equivalente es:

\[
B=L=\sqrt{125\ \text{m}^2}
\]

\[
B=L=11.18\ \text{m}
\]

La carga total es:

\[
Q=750\ \text{t}
\]

La presión aplicada es:

\[
q=\frac{Q}{A}
\]

\[
q=\frac{750\ \text{t}}{125\ \text{m}^2}
\]

\[
q=6\ \text{t/m}^2
\]

---

# Paso 7: Esfuerzo mediante el método \(2:1\)

El método considera una dispersión de \(2V:1H\).

**Fórmula a usar:**

\[
\Delta\sigma_z=
\frac{Q}{(B+z)(L+z)}
\]

Como la base equivalente es cuadrada:

\[
\Delta\sigma_z=
\frac{750}{(11.18+z)^2}
\]

La profundidad \(z\) comienza bajo la losa.

---

# Paso 8: Profundidad del bulbo

El profesor indicó terminar al \(10\%\).

El esfuerzo superior es:

\[
\Delta\sigma_1=6\ \text{t/m}^2
\]

El \(10\%\) de la carga es:

\[
\Delta\sigma_3=0.10(6)
\]

\[
\Delta\sigma_3=0.60\ \text{t/m}^2
\]

Igualamos la fórmula del método \(2:1\):

\[
0.60=\frac{750}{(11.18+z_3)^2}
\]

Multiplicando:

\[
0.60(11.18+z_3)^2=750
\]

Dividiendo entre \(0.60\):

\[
(11.18+z_3)^2=1250
\]

Aplicando raíz cuadrada:

\[
11.18+z_3=\sqrt{1250}
\]

\[
11.18+z_3=35.36
\]

Despejando:

\[
z_3=35.36-11.18
\]

\[
z_3=24.18\ \text{m}
\]

## Relación con la base

\[
\frac{z_3}{B}=\frac{24.18}{11.18}
\]

\[
\frac{z_3}{B}=2.16
\]

Por tanto:

\[
z_3=2.16B
\]

El resultado está entre \(2B\) y \(3B\).

---

# Paso 9: Verificar el espesor usado

La excavación mide:

\[
D_f=3.33\ \text{m}
\]

El suelo restante mide:

\[
H_{restante}=40-3.33
\]

\[
H_{restante}=36.67\ \text{m}
\]

El bulbo alcanza:

\[
H=24.18\ \text{m}
\]

Entonces:

\[
24.18\ \text{m}<36.67\ \text{m}
\]

El bulbo no llega al fondo del estrato.

No usamos los \(36.67\ \text{m}\) completos.

## Esfuerzo en el fondo del estrato

\[
\Delta\sigma_{fondo}
=
\frac{750}{(11.18+36.67)^2}
\]

\[
\Delta\sigma_{fondo}=0.328\ \text{t/m}^2
\]

Su porcentaje es:

\[
\frac{0.328}{6}(100)=5.46\%
\]

El esfuerzo ya sería menor al \(10\%\).

---

# Paso 10: Esfuerzos para Simpson

Simpson necesita tres esfuerzos:

- Esfuerzo superior.
- Esfuerzo central.
- Esfuerzo inferior.

## Esfuerzo superior

\[
z_1=0\ \text{m}
\]

\[
\Delta\sigma_1
=
\frac{750}{(11.18+0)^2}
\]

\[
\Delta\sigma_1=6.00\ \text{t/m}^2
\]

## Esfuerzo central

La mitad del bulbo es:

\[
z_2=\frac{z_3}{2}
\]

\[
z_2=\frac{24.18}{2}
\]

\[
z_2=12.09\ \text{m}
\]

El esfuerzo central es:

\[
\Delta\sigma_2
=
\frac{750}{(11.18+12.09)^2}
\]

\[
\Delta\sigma_2
=
\frac{750}{23.27^2}
\]

\[
\Delta\sigma_2=1.385\ \text{t/m}^2
\]

## Esfuerzo inferior

En el final del bulbo:

\[
z_3=24.18\ \text{m}
\]

\[
\Delta\sigma_3=0.60\ \text{t/m}^2
\]

---

# Paso 11: Esfuerzo promedio con Simpson

**Fórmula a usar:**

\[
\Delta\sigma_{prom}
=
\frac{
\Delta\sigma_1+4\Delta\sigma_2+\Delta\sigma_3
}{6}
\]

**Reemplazo:**

\[
\Delta\sigma_{prom}
=
\frac{
6.00+4(1.385)+0.60
}{6}
\]

**Cálculo:**

\[
\Delta\sigma_{prom}
=
\frac{6.00+5.54+0.60}{6}
\]

\[
\Delta\sigma_{prom}
=
\frac{12.14}{6}
\]

**Resultado:**

\[
\Delta\sigma_{prom}=2.024\ \text{t/m}^2
\]

---

# Paso 12: Esfuerzo inicial en el centro

La profundidad central desde el terreno original es:

\[
z_c=D_f+\frac{H}{2}
\]

**Reemplazo:**

\[
z_c=3.33+\frac{24.18}{2}
\]

\[
z_c=3.33+12.09
\]

\[
z_c=15.42\ \text{m}
\]

Usamos el peso saturado indicado.

\[
\sigma_0=\gamma_{sat}z_c
\]

\[
\sigma_0=(1.8)(15.42)
\]

\[
\sigma_0=27.76\ \text{t/m}^2
\]

La presión de preconsolidación es:

\[
P_c=6\ \text{t/m}^2
\]

La comparación es:

\[
\sigma_0>P_c
\]

Con los datos entregados, usamos \(C_c\).

---

# Paso 13: Consolidación primaria

**Fórmula a usar:**

\[
S_c=
\frac{C_cH}{1+e_0}
\log_{10}
\left(
\frac{\sigma_0+\Delta\sigma_{prom}}{\sigma_0}
\right)
\]

**Reemplazo:**

\[
S_c=
\frac{(0.25)(24.18)}{1+1.30}
\log_{10}
\left(
\frac{27.76+2.024}{27.76}
\right)
\]

Sumamos el esfuerzo final:

\[
27.76+2.024=29.784\ \text{t/m}^2
\]

Entonces:

\[
S_c=
\frac{6.045}{2.30}
\log_{10}
\left(
\frac{29.784}{27.76}
\right)
\]

\[
S_c=
2.628\log_{10}(1.0729)
\]

\[
S_c=(2.628)(0.03056)
\]

\[
S_c=0.0803\ \text{m}
\]

**Resultado:**

\[
S_c=8.03\ \text{cm}
\]

---

# Paso 14: Consolidación secundaria

**Fórmula a usar:**

\[
S_s=
\frac{C_\alpha H}{1+e_f}
\log_{10}
\left(
\frac{t_2}{t_1}
\right)
\]

Los tiempos son:

\[
t_1=1\ \text{año}
\]

\[
t_2=10\ \text{años}
\]

**Reemplazo:**

\[
S_s=
\frac{(0.002)(24.18)}{1+0.81}
\log_{10}
\left(
\frac{10}{1}
\right)
\]

Como:

\[
\log_{10}(10)=1
\]

Entonces:

\[
S_s=
\frac{0.04836}{1.81}
\]

\[
S_s=0.0267\ \text{m}
\]

**Resultado:**

\[
S_s=2.67\ \text{cm}
\]

---

# Paso 15: Asentamiento elástico

Las fórmulas disponibles requieren \(V_p\) y \(V_s\).

\[
E=
\frac{2\gamma_{sat}V_s^2(1+\nu)}{g}
\]

\[
\nu=
\frac{V_p^2-2V_s^2}
{2(V_p^2-V_s^2)}
\]

**Falta este dato: \(V_p\).**

**Falta este dato: \(V_s\).**

No podemos calcular \(E\) sin esos valores.

Por tanto, falta el asentamiento elástico numérico.

---

# Paso 16: Asentamiento conocido

\[
S_{conocido}=S_c+S_s
\]

\[
S_{conocido}=8.03+2.67
\]

\[
S_{conocido}=10.70\ \text{cm}
\]

El asentamiento total sería:

\[
S_T=S_e+S_c+S_s
\]

\[
S_T=S_e+10.70\ \text{cm}
\]

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Excavación compensada | \(3.33\ \text{m}\) |
| Capacidad última Terzaghi | \(701.43\ \text{t/m}^2\) |
| Capacidad admisible | \(233.81\ \text{t/m}^2\) |
| Base equivalente | \(11.18\ \text{m}\) |
| Profundidad del bulbo | \(24.18\ \text{m}\) |
| Profundidad respecto a \(B\) | \(2.16B\) |
| Esfuerzo superior | \(6.00\ \text{t/m}^2\) |
| Esfuerzo central | \(1.385\ \text{t/m}^2\) |
| Esfuerzo inferior | \(0.60\ \text{t/m}^2\) |
| Esfuerzo promedio Simpson | \(2.024\ \text{t/m}^2\) |
| Consolidación primaria | \(8.03\ \text{cm}\) |
| Consolidación secundaria | \(2.67\ \text{cm}\) |
| Asentamiento conocido | \(10.70\ \text{cm}\) |
| Asentamiento elástico | Faltan \(V_p\) y \(V_s\) |

# Verificación de la compensación

La presión neta final es:

\[
q_{neta}=q-\gamma_{sat}D_f
\]

\[
q_{neta}=6-1.8(3.33)
\]

\[
q_{neta}=0\ \text{t/m}^2
\]

El cálculo \(2:1\) usa la presión bruta solicitada.

La compensación ideal anula el aumento neto final.

**User:** si no me ubieran dado el Pc como ubiera sabido si debia usar el Cc o Cr

**Assistant:** Sin \(P_c\), no podrías decidirlo con seguridad.

\(P_c\) separa las dos zonas de la curva:

\[
\text{Recompresión} \rightarrow P_c \rightarrow \text{Compresión virgen}
\]

| Estado del suelo | Índice usado |
|---|---:|
| Antes de superar \(P_c\) | \(C_r\) |
| Después de superar \(P_c\) | \(C_c\) |

Primero calculas:

\[
\sigma'_0=\text{esfuerzo efectivo inicial}
\]

\[
\sigma'_f=\sigma'_0+\Delta\sigma
\]

Luego comparas con \(P_c\).

## Caso 1: Todo bajo \(P_c\)

\[
\sigma'_f\leq P_c
\]

Se usa:

\[
C_r
\]

El suelo ya soportó esa carga anteriormente.

## Caso 2: Todo sobre \(P_c\)

\[
\sigma'_0\geq P_c
\]

Se usa:

\[
C_c
\]

El suelo está en compresión virgen.

## Caso 3: La carga cruza \(P_c\)

\[
\sigma'_0<P_c<\sigma'_f
\]

Se usan ambos índices:

\[
S=
\frac{C_rH}{1+e_0}
\log_{10}\left(\frac{P_c}{\sigma'_0}\right)
+
\frac{C_cH}{1+e_0}
\log_{10}\left(\frac{\sigma'_f}{P_c}\right)
\]

## Sin conocer \(P_c\)

Necesitarías uno de estos datos:

- Curva de consolidación del ensayo.
- Razón de sobreconsolidación, llamada \(OCR\).
- Indicación de suelo normalmente consolidado.
- Indicación de suelo sobreconsolidado.

Si dicen “normalmente consolidado”, usas \(C_c\).

Si dicen “sobreconsolidado”, todavía necesitas \(P_c\).

**Conclusión:** sin \(P_c\) ni estado del suelo, falta información.

**User:** para el acentamiento elastico usa v=0.5 y un E tipico del concreto

**Assistant:** # Paso 15: Asentamiento elástico solicitado

Usaremos estas suposiciones:

\[
\nu=0.50
\]

Para un concreto normal:

\[
E=25\ \text{GPa}
\]

Conversión:

\[
E=25\,000\ \text{MPa}
\]

\[
E=25\,000\,000\ \text{kN/m}^2
\]

\[
E=2\,549\,290\ \text{t/m}^2
\]

Usaremos un factor de influencia simplificado:

\[
I_s=1
\]

## Fórmula a usar

\[
S_e=
\frac{qB(1-\nu^2)}{E}I_s
\]

## Reemplazo

\[
S_e=
\frac{
(6\ \text{t/m}^2)(11.18\ \text{m})(1-0.50^2)
}{
2\,549\,290\ \text{t/m}^2
}(1)
\]

## Cálculo

\[
1-0.50^2=0.75
\]

\[
S_e=
\frac{6(11.18)(0.75)}{2\,549\,290}
\]

\[
S_e=
\frac{50.31}{2\,549\,290}
\]

\[
S_e=0.00001973\ \text{m}
\]

Conversión:

\[
S_e=0.0197\ \text{mm}
\]

\[
S_e=0.00197\ \text{cm}
\]

## Resultado

\[
S_e\approx0.02\ \text{mm}
\]

---

# Paso 16: Asentamiento total

\[
S_T=S_e+S_c+S_s
\]

\[
S_T=0.00197+8.03+2.67
\]

\[
S_T=10.702\ \text{cm}
\]

Redondeando:

\[
S_T=10.70\ \text{cm}
\]

| Asentamiento | Resultado |
|---|---:|
| Elástico | \(0.00197\ \text{cm}\) |
| Primario | \(8.03\ \text{cm}\) |
| Secundario | \(2.67\ \text{cm}\) |
| Total | \(10.70\ \text{cm}\) |

## Aclaración importante

Este cálculo usa el módulo del concreto solicitado.

El asentamiento geotécnico requiere el módulo del suelo.

El módulo del concreto produce un valor casi nulo.

Con compensación completa, la presión neta también sería cero.

**User:** espera E y v en los calculos debe ser del sulo o de la losa

**Assistant:** Para el **asentamiento elástico**, ambos pertenecen al **suelo**:

\[
E=E_s=\text{módulo elástico del suelo}
\]

\[
\nu=\nu_s=\text{Poisson del suelo}
\]

La cadena es:

\[
\text{Carga}\rightarrow\text{deformación del suelo}\rightarrow\text{asentamiento}
\]

| Cálculo | \(E\) y \(\nu\) usados |
|---|---|
| Asentamiento del terreno | Suelo |
| Flexión de la losa | Concreto |
| Diseño estructural | Concreto |

Las fórmulas entregadas también corresponden al suelo:

\[
E_s=\frac{2\gamma_{sat}V_s^2(1+\nu_s)}{g}
\]

\[
\nu_s=
\frac{V_p^2-2V_s^2}
{2(V_p^2-V_s^2)}
\]

Por tanto, el cálculo anterior con concreto debe descartarse.

Para este suelo SM, necesitamos \(E_s\) y \(\nu_s\).

Sin ellos:

\[
S_e=\text{no calculable todavía}
\]

El asentamiento total queda:

\[
S_T=S_e+8.03+2.67
\]

\[
S_T=S_e+10.70\ \text{cm}
\]

El valor \(\nu=0.50\) también debe pertenecer al suelo.

**User:** haga el ejersicio 2

**Assistant:** # Ejercicio N.° 2

## Enunciado

Para el ejercicio anterior, proponer un grupo de pilotes.

Los pilotes tienen un diámetro de \(50\ \text{cm}\).

No se realiza excavación de compensación.

---

# Datos

| Dato | Valor |
|---|---:|
| Área de la edificación | \(125\ \text{m}^2\) |
| Carga aplicada | \(6\ \text{t/m}^2\) |
| Carga total | \(750\ \text{t}\) |
| Diámetro del pilote | \(0.50\ \text{m}\) |
| Cohesión | \(5\ \text{t/m}^2\) |
| Fricción | \(34^\circ\) |
| Peso saturado | \(1.8\ \text{t/m}^3\) |
| Espesor del suelo | \(40\ \text{m}\) |
| Factor de seguridad | 3 |
| \(N_c\) | 42.16 |
| \(N_q\) | 29.44 |

Usaremos el peso saturado indicado.

---

# Paso 1: Carga total

**Fórmula a usar:**

\[
Q=qA
\]

**Reemplazo:**

\[
Q=(6\ \text{t/m}^2)(125\ \text{m}^2)
\]

**Resultado:**

\[
Q=750\ \text{t}
\]

---

# Paso 2: Proponer el grupo

La planta contiene cinco módulos de \(25\ \text{m}^2\).

Proponemos un pilote bajo cada módulo.

|  | P2 |  |
|---|---|---|
| P1 | P3 | P4 |
|  | P5 |  |

Por tanto:

\[
n=5\ \text{pilotes}
\]

La separación entre centros será:

\[
S=5\ \text{m}
\]

La carga por pilote es:

\[
Q_{aplicada}=\frac{750\ \text{t}}{5}
\]

\[
Q_{aplicada}=150\ \text{t}
\]

---

# Paso 3: Revisar la separación

El criterio del profesor es:

\[
S\geq3D
\]

**Reemplazo:**

\[
3D=3(0.50\ \text{m})
\]

\[
3D=1.50\ \text{m}
\]

Comparación:

\[
5\ \text{m}>1.50\ \text{m}
\]

También verificamos el perímetro:

\[
p=\pi D
\]

\[
p=\pi(0.50\ \text{m})
\]

\[
p=1.571\ \text{m}
\]

Entonces:

\[
5\ \text{m}>1.571\ \text{m}
\]

Los pilotes están bien separados.

Podemos considerar:

\[
E_g\approx1
\]

Cada pilote trabaja casi individualmente.

---

# Paso 4: Área y perímetro del pilote

## Área de punta

**Fórmula a usar:**

\[
A_p=\frac{\pi D^2}{4}
\]

**Reemplazo:**

\[
A_p=\frac{\pi(0.50\ \text{m})^2}{4}
\]

**Resultado:**

\[
A_p=0.19635\ \text{m}^2
\]

## Perímetro

\[
p=\pi D
\]

\[
p=\pi(0.50\ \text{m})
\]

\[
p=1.5708\ \text{m}
\]

---

# Paso 5: Capacidad por punta

Las diapositivas presentan:

\[
q_p=cN_c+qN_q
\]

Como no existe excavación:

\[
q=\gamma_{sat}L
\]

Entonces:

\[
q=(1.8)L
\]

La resistencia unitaria de punta será:

\[
q_p=5(42.16)+(1.8L)(29.44)
\]

\[
q_p=210.80+52.992L
\]

La capacidad de punta es:

\[
Q_p=A_pq_p
\]

**Reemplazo:**

\[
Q_p=0.19635(210.80+52.992L)
\]

**Resultado:**

\[
Q_p=41.39+10.405L
\]

Las unidades de \(Q_p\) son toneladas.

---

# Paso 6: Capacidad por fuste

Para un suelo friccionante:

\[
Q_s=pLf
\]

La resistencia por fricción es:

\[
f=K\sigma_v\tan\delta
\]

## Coeficiente \(K\)

\[
K=1-\sin\phi
\]

\[
K=1-\sin34^\circ
\]

\[
K=0.4408
\]

## Fricción suelo-pilote

\[
\delta=\frac{2}{3}\phi
\]

\[
\delta=\frac{2}{3}(34^\circ)
\]

\[
\delta=22.67^\circ
\]

## Esfuerzo vertical promedio

El esfuerzo se evalúa a media profundidad.

\[
\sigma_{v,prom}
=
\gamma_{sat}\frac{L}{2}
\]

\[
\sigma_{v,prom}
=
1.8\frac{L}{2}
\]

\[
\sigma_{v,prom}=0.9L
\]

## Fricción unitaria promedio

\[
f=K\sigma_{v,prom}\tan\delta
\]

\[
f=(0.4408)(0.9L)\tan22.67^\circ
\]

\[
f=0.1657L
\]

## Capacidad por fuste

\[
Q_s=pLf
\]

\[
Q_s=(1.5708)L(0.1657L)
\]

\[
Q_s=0.2603L^2
\]

Las unidades de \(Q_s\) son toneladas.

---

# Paso 7: Capacidad última del pilote

**Fórmula a usar:**

\[
Q_u=Q_p+Q_s
\]

**Reemplazo:**

\[
Q_u=
41.39+10.405L+0.2603L^2
\]

---

# Paso 8: Capacidad admisible

**Fórmula a usar:**

\[
Q_{adm}=\frac{Q_u}{FS}
\]

Cada pilote debe soportar:

\[
Q_{adm}=150\ \text{t}
\]

Por tanto:

\[
150=
\frac{
41.39+10.405L+0.2603L^2
}{3}
\]

Multiplicando por tres:

\[
450=
41.39+10.405L+0.2603L^2
\]

Ordenando:

\[
0.2603L^2+10.405L-408.61=0
\]

Aplicamos la fórmula cuadrática:

\[
L=
\frac{
-10.405+
\sqrt{10.405^2-4(0.2603)(-408.61)}
}{
2(0.2603)
}
\]

El resultado positivo es:

\[
L=24.39\ \text{m}
\]

Adoptamos una longitud mayor:

\[
L=25\ \text{m}
\]

---

# Paso 9: Verificar la longitud adoptada

## Capacidad por punta

\[
Q_p=41.39+10.405(25)
\]

\[
Q_p=301.51\ \text{t}
\]

## Capacidad por fuste

\[
Q_s=0.2603(25)^2
\]

\[
Q_s=162.66\ \text{t}
\]

## Capacidad última

\[
Q_u=Q_p+Q_s
\]

\[
Q_u=301.51+162.66
\]

\[
Q_u=464.17\ \text{t}
\]

## Capacidad admisible

\[
Q_{adm}=\frac{464.17}{3}
\]

\[
Q_{adm}=154.72\ \text{t}
\]

## Verificación individual

\[
Q_{adm}\geq Q_{aplicada}
\]

\[
154.72\ \text{t}>150\ \text{t}
\]

Cada pilote cumple.

---

# Paso 10: Capacidad del grupo

**Fórmula a usar:**

\[
Q_{adm,grupo}=nE_gQ_{adm}
\]

**Reemplazo:**

\[
Q_{adm,grupo}
=
5(1)(154.72\ \text{t})
\]

\[
Q_{adm,grupo}=773.62\ \text{t}
\]

## Verificación

\[
Q_{adm,grupo}\geq Q_{edificio}
\]

\[
773.62\ \text{t}>750\ \text{t}
\]

El grupo cumple.

---

# Paso 11: Verificar el estrato

La longitud adoptada es:

\[
L=25\ \text{m}
\]

El estrato mide:

\[
H=40\ \text{m}
\]

Entonces:

\[
25\ \text{m}<40\ \text{m}
\]

Las puntas permanecen dentro del suelo SM.

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Número de pilotes | 5 |
| Diámetro | \(0.50\ \text{m}\) |
| Longitud adoptada | \(25\ \text{m}\) |
| Separación | \(5\ \text{m}\) |
| Carga por pilote | \(150\ \text{t}\) |
| Capacidad por punta | \(301.51\ \text{t}\) |
| Capacidad por fuste | \(162.66\ \text{t}\) |
| Capacidad última individual | \(464.17\ \text{t}\) |
| Capacidad admisible individual | \(154.72\ \text{t}\) |
| Eficiencia aproximada | 1.00 |
| Capacidad admisible grupal | \(773.62\ \text{t}\) |
| Carga del edificio | \(750\ \text{t}\) |

# Verificación final

\[
773.62\ \text{t}>750\ \text{t}
\]

La propuesta cumple por capacidad vertical.

No se añadió el peso del cabezal.

Ese peso no aparece en el enunciado.

**User:** hazlo con losa equivalente y con el metodo 2 a 1

**Assistant:** # Ejercicio N.° 2 con losa equivalente

## Propuesta adoptada

Conservamos el grupo calculado anteriormente:

| Dato | Valor |
|---|---:|
| Número de pilotes | 5 |
| Diámetro | \(0.50\ \text{m}\) |
| Longitud | \(25\ \text{m}\) |
| Separación | \(5\ \text{m}\) |
| Carga total | \(750\ \text{t}\) |
| Capacidad grupal | \(773.62\ \text{t}\) |

La capacidad grupal supera la carga aplicada:

\[
773.62\ \text{t}>750\ \text{t}
\]

Ahora calculamos el asentamiento del grupo.

---

# Paso 1: Área de la losa equivalente

La losa real tiene esta área:

\[
A=125\ \text{m}^2
\]

Usamos una losa cuadrada con igual área.

\[
B=L=\sqrt{A}
\]

**Reemplazo:**

\[
B=L=\sqrt{125\ \text{m}^2}
\]

**Resultado:**

\[
B=L=11.18\ \text{m}
\]

---

# Paso 2: Ubicación de la losa equivalente

No existe un estrato firme bajo las puntas.

El suelo SM continúa hasta \(40\ \text{m}\).

Usamos la losa equivalente a dos tercios del pilote.

\[
z_{eq}=\frac{2}{3}L_p
\]

**Reemplazo:**

\[
z_{eq}=\frac{2}{3}(25\ \text{m})
\]

**Resultado:**

\[
z_{eq}=16.67\ \text{m}
\]

La losa equivalente queda bajo el terreno natural.

---

# Paso 3: Presión sobre la losa equivalente

**Fórmula a usar:**

\[
q=\frac{Q}{A}
\]

**Reemplazo:**

\[
q=\frac{750\ \text{t}}{125\ \text{m}^2}
\]

**Resultado:**

\[
q=6\ \text{t/m}^2
\]

No existe excavación de compensación.

Por tanto, usamos toda la presión aplicada.

---

# Paso 4: Espesor disponible bajo la losa

El estrato termina a \(40\ \text{m}\).

La losa equivalente está a \(16.67\ \text{m}\).

\[
H=40-16.67
\]

\[
H=23.33\ \text{m}
\]

Este es el suelo disponible bajo la losa.

---

# Paso 5: Método \(2:1\)

La presión a una profundidad \(z\) será:

\[
\Delta\sigma_z
=
\frac{Q}{(B+z)(L+z)}
\]

Como la losa equivalente es cuadrada:

\[
\Delta\sigma_z
=
\frac{750}{(11.18+z)^2}
\]

La profundidad comienza bajo la losa equivalente.

---

# Paso 6: Profundidad teórica del bulbo

El bulbo terminaría al \(10\%\) de la presión.

\[
\Delta\sigma_{10\%}=0.10(6)
\]

\[
\Delta\sigma_{10\%}=0.60\ \text{t/m}^2
\]

Igualamos:

\[
0.60=\frac{750}{(11.18+z)^2}
\]

\[
(11.18+z)^2=\frac{750}{0.60}
\]

\[
(11.18+z)^2=1250
\]

\[
11.18+z=35.36
\]

\[
z=24.18\ \text{m}
\]

La profundidad teórica sería:

\[
z_{10\%}=24.18\ \text{m}
\]

Pero solamente tenemos:

\[
H=23.33\ \text{m}
\]

Por tanto, el estrato termina primero.

Usaremos:

\[
H=23.33\ \text{m}
\]

---

# Paso 7: Esfuerzos para Simpson

Necesitamos tres esfuerzos:

\[
\Delta\sigma_1,\quad
\Delta\sigma_2,\quad
\Delta\sigma_3
\]

## Esfuerzo superior

En la losa equivalente:

\[
z_1=0
\]

\[
\Delta\sigma_1
=
\frac{750}{(11.18+0)^2}
\]

\[
\Delta\sigma_1=6.00\ \text{t/m}^2
\]

## Esfuerzo central

La mitad del espesor es:

\[
z_2=\frac{23.33}{2}
\]

\[
z_2=11.67\ \text{m}
\]

El esfuerzo central es:

\[
\Delta\sigma_2
=
\frac{750}{(11.18+11.67)^2}
\]

\[
\Delta\sigma_2
=
\frac{750}{22.85^2}
\]

\[
\Delta\sigma_2=1.437\ \text{t/m}^2
\]

## Esfuerzo inferior

En el fondo del estrato:

\[
z_3=23.33\ \text{m}
\]

\[
\Delta\sigma_3
=
\frac{750}{(11.18+23.33)^2}
\]

\[
\Delta\sigma_3
=
\frac{750}{34.51^2}
\]

\[
\Delta\sigma_3=0.630\ \text{t/m}^2
\]

---

# Paso 8: Revisar el porcentaje inferior

\[
\%\Delta\sigma_3
=
\frac{\Delta\sigma_3}{q}(100)
\]

\[
\%\Delta\sigma_3
=
\frac{0.630}{6}(100)
\]

\[
\%\Delta\sigma_3=10.49\%
\]

El esfuerzo todavía supera ligeramente el \(10\%\).

Sin embargo, el estrato termina en ese punto.

Por eso no podemos extender el cálculo dentro del mismo suelo.

---

# Paso 9: Esfuerzo promedio con Simpson

**Fórmula a usar:**

\[
\Delta\sigma_{prom}
=
\frac{
\Delta\sigma_1
+4\Delta\sigma_2
+\Delta\sigma_3
}{6}
\]

**Reemplazo:**

\[
\Delta\sigma_{prom}
=
\frac{
6.00+4(1.437)+0.630
}{6}
\]

**Cálculo:**

\[
\Delta\sigma_{prom}
=
\frac{
6.00+5.748+0.630
}{6}
\]

\[
\Delta\sigma_{prom}
=
\frac{12.378}{6}
\]

**Resultado:**

\[
\Delta\sigma_{prom}=2.063\ \text{t/m}^2
\]

---

# Paso 10: Esfuerzo inicial en el centro

La profundidad central desde el terreno es:

\[
z_c=z_{eq}+\frac{H}{2}
\]

**Reemplazo:**

\[
z_c=16.67+\frac{23.33}{2}
\]

\[
z_c=16.67+11.67
\]

\[
z_c=28.34\ \text{m}
\]

Usamos el peso saturado indicado.

\[
\sigma_0=\gamma_{sat}z_c
\]

\[
\sigma_0=(1.8)(28.34)
\]

\[
\sigma_0=51.01\ \text{t/m}^2
\]

Redondeando:

\[
\sigma_0=51.00\ \text{t/m}^2
\]

---

# Paso 11: Elegir \(C_c\) o \(C_r\)

La presión de preconsolidación es:

\[
P_c=6\ \text{t/m}^2
\]

El esfuerzo inicial es:

\[
\sigma_0=51.00\ \text{t/m}^2
\]

Por tanto:

\[
\sigma_0>P_c
\]

Con los datos entregados, usamos \(C_c\).

\[
C_c=0.25
\]

---

# Paso 12: Consolidación primaria

**Fórmula a usar:**

\[
S_c=
\frac{C_cH}{1+e_0}
\log_{10}
\left(
\frac{\sigma_0+\Delta\sigma_{prom}}{\sigma_0}
\right)
\]

**Reemplazo:**

\[
S_c=
\frac{(0.25)(23.33)}{1+1.30}
\log_{10}
\left(
\frac{51.00+2.063}{51.00}
\right)
\]

Calculamos el esfuerzo final:

\[
\sigma_f=51.00+2.063
\]

\[
\sigma_f=53.063\ \text{t/m}^2
\]

Entonces:

\[
S_c=
\frac{5.8325}{2.30}
\log_{10}
\left(
\frac{53.063}{51.00}
\right)
\]

\[
S_c=
2.536
\log_{10}(1.04045)
\]

\[
S_c=(2.536)(0.01722)
\]

\[
S_c=0.0437\ \text{m}
\]

**Resultado:**

\[
S_c=4.37\ \text{cm}
\]

---

# Paso 13: Consolidación secundaria

**Fórmula a usar:**

\[
S_s=
\frac{C_\alpha H}{1+e_f}
\log_{10}
\left(
\frac{t_2}{t_1}
\right)
\]

Los tiempos son:

\[
t_1=1\ \text{año}
\]

\[
t_2=10\ \text{años}
\]

**Reemplazo:**

\[
S_s=
\frac{(0.002)(23.33)}{1+0.81}
\log_{10}
\left(
\frac{10}{1}
\right)
\]

Como:

\[
\log_{10}(10)=1
\]

Entonces:

\[
S_s=
\frac{0.04666}{1.81}
\]

\[
S_s=0.0258\ \text{m}
\]

**Resultado:**

\[
S_s=2.58\ \text{cm}
\]

---

# Paso 14: Asentamiento elástico

El cálculo requiere propiedades del suelo:

\[
E_s=\text{módulo elástico del suelo}
\]

\[
\nu_s=\text{Poisson del suelo}
\]

**Falta este dato: \(E_s\).**

**Falta este dato: \(\nu_s\).**

No debemos usar propiedades del concreto.

Por tanto:

\[
S_e=\text{pendiente}
\]

---

# Paso 15: Asentamiento conocido

\[
S_{conocido}=S_c+S_s
\]

\[
S_{conocido}=4.37+2.58
\]

\[
S_{conocido}=6.95\ \text{cm}
\]

El asentamiento total será:

\[
S_T=S_e+S_c+S_s
\]

\[
S_T=S_e+6.95\ \text{cm}
\]

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Pilotes | 5 |
| Diámetro | \(0.50\ \text{m}\) |
| Longitud | \(25\ \text{m}\) |
| Capacidad grupal | \(773.62\ \text{t}\) |
| Losa equivalente | \(11.18\times11.18\ \text{m}\) |
| Profundidad equivalente | \(16.67\ \text{m}\) |
| Espesor analizado | \(23.33\ \text{m}\) |
| Esfuerzo superior | \(6.00\ \text{t/m}^2\) |
| Esfuerzo central | \(1.437\ \text{t/m}^2\) |
| Esfuerzo inferior | \(0.630\ \text{t/m}^2\) |
| Promedio Simpson | \(2.063\ \text{t/m}^2\) |
| Consolidación primaria | \(4.37\ \text{cm}\) |
| Consolidación secundaria | \(2.58\ \text{cm}\) |
| Asentamiento conocido | \(6.95\ \text{cm}\) |
| Asentamiento total | \(S_e+6.95\ \text{cm}\) |

## Verificación

\[
773.62\ \text{t}>750\ \text{t}
\]

El grupo cumple por capacidad vertical.

El asentamiento elástico necesita \(E_s\) y \(\nu_s\).

**User:** de donde saco es L=25 m, haz el ejercicio nuevamente usando losa equivalente y metodo 2 a 1 y simpson

**Assistant:** # Ejercicio N.° 2 completo

## Enunciado

Proponer una cimentación mediante un grupo de pilotes.

Cada pilote tiene \(50\ \text{cm}\) de diámetro.

No existe excavación de compensación.

Usaremos:

- Losa equivalente.
- Método \(2:1\).
- Regla de Simpson.

---

# Datos

| Dato | Valor |
|---|---:|
| Área del edificio | \(125\ \text{m}^2\) |
| Carga aplicada | \(6\ \text{t/m}^2\) |
| Carga total | \(750\ \text{t}\) |
| Diámetro del pilote | \(0.50\ \text{m}\) |
| Cohesión | \(5\ \text{t/m}^2\) |
| Fricción | \(34^\circ\) |
| Peso saturado | \(1.8\ \text{t/m}^3\) |
| Espesor del estrato | \(40\ \text{m}\) |
| \(N_c\) | 42.16 |
| \(N_q\) | 29.44 |
| Factor de seguridad | 3 |
| \(e_0\) | 1.30 |
| \(e_f\) | 0.81 |
| \(C_c\) | 0.25 |
| \(P_c\) | \(6\ \text{t/m}^2\) |
| \(C_\alpha\) | 0.002 |

---

# Paso 1: Carga total

**Fórmula a usar:**

\[
Q=qA
\]

**Reemplazo:**

\[
Q=(6\ \text{t/m}^2)(125\ \text{m}^2)
\]

**Resultado:**

\[
Q=750\ \text{t}
\]

---

# Paso 2: Proponer el grupo

Proponemos un pilote bajo cada módulo.

|  | P2 |  |
|---|---|---|
| P1 | P3 | P4 |
|  | P5 |  |

El grupo tiene:

\[
n=5\ \text{pilotes}
\]

La carga aplicada sobre cada pilote será:

\[
Q_{aplicada}=\frac{750}{5}
\]

\[
Q_{aplicada}=150\ \text{t}
\]

La longitud todavía es desconocida.

La representamos mediante:

\[
L_p=\text{longitud del pilote}
\]

---

# Paso 3: Geometría del pilote

## Área de la punta

\[
A_p=\frac{\pi D^2}{4}
\]

\[
A_p=\frac{\pi(0.50)^2}{4}
\]

\[
A_p=0.19635\ \text{m}^2
\]

## Perímetro del pilote

\[
p=\pi D
\]

\[
p=\pi(0.50)
\]

\[
p=1.5708\ \text{m}
\]

---

# Paso 4: Capacidad por punta

La resistencia unitaria de punta es:

\[
q_p=cN_c+qN_q
\]

Como no existe excavación:

\[
q=\gamma_{sat}L_p
\]

\[
q=1.8L_p
\]

Sustituimos:

\[
q_p=5(42.16)+(1.8L_p)(29.44)
\]

\[
q_p=210.80+52.992L_p
\]

La capacidad de punta es:

\[
Q_p=A_pq_p
\]

\[
Q_p=0.19635(210.80+52.992L_p)
\]

\[
Q_p=41.39+10.405L_p
\]

---

# Paso 5: Capacidad por fuste

Para el suelo SM:

\[
Q_s=pL_pf
\]

La resistencia unitaria es:

\[
f=K\sigma_v\tan\delta
\]

## Coeficiente de presión

\[
K=1-\sin\phi
\]

\[
K=1-\sin34^\circ
\]

\[
K=0.4408
\]

## Fricción entre suelo y pilote

\[
\delta=\frac{2}{3}\phi
\]

\[
\delta=\frac{2}{3}(34^\circ)
\]

\[
\delta=22.67^\circ
\]

## Esfuerzo vertical promedio

Evaluamos el esfuerzo a media longitud.

\[
\sigma_{v,prom}
=
\gamma_{sat}\frac{L_p}{2}
\]

\[
\sigma_{v,prom}
=
1.8\frac{L_p}{2}
\]

\[
\sigma_{v,prom}=0.9L_p
\]

## Fricción promedio

\[
f=K\sigma_{v,prom}\tan\delta
\]

\[
f=(0.4408)(0.9L_p)\tan22.67^\circ
\]

\[
f=0.1657L_p
\]

## Capacidad por fuste

\[
Q_s=pL_pf
\]

\[
Q_s=(1.5708)L_p(0.1657L_p)
\]

\[
Q_s=0.2603L_p^2
\]

---

# Paso 6: Calcular la longitud necesaria

La capacidad última es:

\[
Q_u=Q_p+Q_s
\]

\[
Q_u=
41.39+10.405L_p+0.2603L_p^2
\]

La capacidad admisible será:

\[
Q_{adm}=\frac{Q_u}{3}
\]

Cada pilote debe soportar \(150\ \text{t}\).

Por tanto:

\[
150=
\frac{
41.39+10.405L_p+0.2603L_p^2
}{3}
\]

Multiplicamos por tres:

\[
450=
41.39+10.405L_p+0.2603L_p^2
\]

Ordenamos la ecuación:

\[
0.2603L_p^2+10.405L_p-408.61=0
\]

Aplicamos la fórmula cuadrática:

\[
L_p=
\frac{
-10.405+
\sqrt{
10.405^2-4(0.2603)(-408.61)
}
}{
2(0.2603)
}
\]

La raíz positiva es:

\[
L_p=24.39\ \text{m}
\]

Redondeamos hacia arriba:

\[
L_p=25\ \text{m}
\]

**De aquí sale la longitud de \(25\ \text{m}\).**

---

# Paso 7: Verificar los pilotes de \(25\ \text{m}\)

## Capacidad por punta

\[
Q_p=41.39+10.405(25)
\]

\[
Q_p=301.51\ \text{t}
\]

## Capacidad por fuste

\[
Q_s=0.2603(25)^2
\]

\[
Q_s=162.66\ \text{t}
\]

## Capacidad última individual

\[
Q_u=301.51+162.66
\]

\[
Q_u=464.17\ \text{t}
\]

## Capacidad admisible individual

\[
Q_{adm}=\frac{464.17}{3}
\]

\[
Q_{adm}=154.72\ \text{t}
\]

## Verificación

\[
154.72\ \text{t}>150\ \text{t}
\]

Cada pilote cumple.

---

# Paso 8: Revisar la separación

La separación propuesta es:

\[
S=5\ \text{m}
\]

El mínimo recomendado es:

\[
S_{min}=3D
\]

\[
S_{min}=3(0.50)
\]

\[
S_{min}=1.50\ \text{m}
\]

Comparación:

\[
5\ \text{m}>1.50\ \text{m}
\]

Los pilotes están bien separados.

Entonces:

\[
E_g\approx1
\]

---

# Paso 9: Capacidad del grupo

\[
Q_{adm,grupo}=nE_gQ_{adm}
\]

\[
Q_{adm,grupo}=5(1)(154.72)
\]

\[
Q_{adm,grupo}=773.62\ \text{t}
\]

## Verificación

\[
773.62\ \text{t}>750\ \text{t}
\]

El grupo cumple por capacidad vertical.

---

# Paso 10: Dimensiones de la losa equivalente

El área de la cimentación es:

\[
A=125\ \text{m}^2
\]

Usamos una losa cuadrada equivalente.

\[
B_{eq}=L_{eq}=\sqrt{A}
\]

\[
B_{eq}=L_{eq}=\sqrt{125}
\]

\[
B_{eq}=L_{eq}=11.18\ \text{m}
\]

---

# Paso 11: Profundidad de la losa equivalente

No existe un estrato firme bajo las puntas.

Usamos dos tercios de la longitud del pilote.

\[
z_{eq}=\frac{2}{3}L_p
\]

\[
z_{eq}=\frac{2}{3}(25)
\]

\[
z_{eq}=16.67\ \text{m}
\]

La losa equivalente queda a:

\[
z_{eq}=16.67\ \text{m}
\]

---

# Paso 12: Espesor bajo la losa equivalente

El estrato termina a \(40\ \text{m}\).

\[
H=40-z_{eq}
\]

\[
H=40-16.67
\]

\[
H=23.33\ \text{m}
\]

---

# Paso 13: Presión sobre la losa equivalente

\[
q=\frac{Q}{A}
\]

\[
q=\frac{750}{125}
\]

\[
q=6\ \text{t/m}^2
\]

No existe excavación de compensación.

Por eso usamos la presión completa.

---

# Paso 14: Método \(2:1\)

El esfuerzo bajo la losa será:

\[
\Delta\sigma_z
=
\frac{Q}
{(B_{eq}+z)(L_{eq}+z)}
\]

Como la losa es cuadrada:

\[
\Delta\sigma_z
=
\frac{750}
{(11.18+z)^2}
\]

---

# Paso 15: Profundidad teórica del \(10\%\)

El \(10\%\) de la presión es:

\[
\Delta\sigma_{10\%}=0.10(6)
\]

\[
\Delta\sigma_{10\%}=0.60\ \text{t/m}^2
\]

Igualamos:

\[
0.60=
\frac{750}{(11.18+z)^2}
\]

\[
(11.18+z)^2=1250
\]

\[
11.18+z=35.36
\]

\[
z=24.18\ \text{m}
\]

Pero el suelo disponible mide:

\[
H=23.33\ \text{m}
\]

El estrato termina antes del \(10\%\).

Usamos:

\[
H=23.33\ \text{m}
\]

---

# Paso 16: Esfuerzo superior

En la losa equivalente:

\[
z_1=0
\]

\[
\Delta\sigma_1
=
\frac{750}{(11.18)^2}
\]

\[
\Delta\sigma_1=6.00\ \text{t/m}^2
\]

---

# Paso 17: Esfuerzo central

La profundidad central es:

\[
z_2=\frac{H}{2}
\]

\[
z_2=\frac{23.33}{2}
\]

\[
z_2=11.67\ \text{m}
\]

Aplicamos el método \(2:1\):

\[
\Delta\sigma_2
=
\frac{750}{(11.18+11.67)^2}
\]

\[
\Delta\sigma_2
=
\frac{750}{22.85^2}
\]

\[
\Delta\sigma_2=1.437\ \text{t/m}^2
\]

---

# Paso 18: Esfuerzo inferior

La profundidad inferior es:

\[
z_3=23.33\ \text{m}
\]

\[
\Delta\sigma_3
=
\frac{750}{(11.18+23.33)^2}
\]

\[
\Delta\sigma_3
=
\frac{750}{34.51^2}
\]

\[
\Delta\sigma_3=0.630\ \text{t/m}^2
\]

Este esfuerzo representa:

\[
\frac{0.630}{6}(100)=10.49\%
\]

El estrato termina ligeramente antes del \(10\%\).

---

# Paso 19: Esfuerzo promedio con Simpson

**Fórmula a usar:**

\[
\Delta\sigma_{prom}
=
\frac{
\Delta\sigma_1+
4\Delta\sigma_2+
\Delta\sigma_3
}{6}
\]

**Reemplazo:**

\[
\Delta\sigma_{prom}
=
\frac{
6.00+4(1.437)+0.630
}{6}
\]

\[
\Delta\sigma_{prom}
=
\frac{
6.00+5.748+0.630
}{6}
\]

\[
\Delta\sigma_{prom}
=
\frac{12.378}{6}
\]

**Resultado:**

\[
\Delta\sigma_{prom}
=
2.063\ \text{t/m}^2
\]

---

# Paso 20: Esfuerzo inicial central

La profundidad desde el terreno es:

\[
z_c=z_{eq}+\frac{H}{2}
\]

\[
z_c=16.67+11.67
\]

\[
z_c=28.34\ \text{m}
\]

Usamos el peso saturado indicado.

\[
\sigma_0=\gamma_{sat}z_c
\]

\[
\sigma_0=(1.8)(28.34)
\]

\[
\sigma_0=51.01\ \text{t/m}^2
\]

Redondeamos:

\[
\sigma_0=51.00\ \text{t/m}^2
\]

---

# Paso 21: Elegir el índice

\[
P_c=6\ \text{t/m}^2
\]

\[
\sigma_0=51.00\ \text{t/m}^2
\]

Entonces:

\[
\sigma_0>P_c
\]

Usamos:

\[
C_c=0.25
\]

---

# Paso 22: Consolidación primaria

**Fórmula a usar:**

\[
S_c=
\frac{C_cH}{1+e_0}
\log_{10}
\left(
\frac{
\sigma_0+\Delta\sigma_{prom}
}{
\sigma_0
}
\right)
\]

**Reemplazo:**

\[
S_c=
\frac{(0.25)(23.33)}{1+1.30}
\log_{10}
\left(
\frac{51.00+2.063}{51.00}
\right)
\]

\[
S_c=
\frac{5.8325}{2.30}
\log_{10}(1.04045)
\]

\[
S_c=(2.536)(0.01722)
\]

\[
S_c=0.0437\ \text{m}
\]

**Resultado:**

\[
S_c=4.37\ \text{cm}
\]

---

# Paso 23: Consolidación secundaria

**Fórmula a usar:**

\[
S_s=
\frac{C_\alpha H}{1+e_f}
\log_{10}
\left(
\frac{t_2}{t_1}
\right)
\]

**Reemplazo:**

\[
S_s=
\frac{(0.002)(23.33)}{1+0.81}
\log_{10}
\left(
\frac{10}{1}
\right)
\]

\[
S_s=
\frac{0.04666}{1.81}(1)
\]

\[
S_s=0.0258\ \text{m}
\]

**Resultado:**

\[
S_s=2.58\ \text{cm}
\]

---

# Paso 24: Asentamiento elástico

El asentamiento elástico necesita:

\[
E_s=\text{módulo del suelo}
\]

\[
\nu_s=\text{Poisson del suelo}
\]

**Falta este dato: \(E_s\).**

**Falta este dato: \(\nu_s\).**

No debemos usar propiedades del concreto.

Por tanto:

\[
S_e=\text{pendiente}
\]

---

# Paso 25: Asentamiento conocido

\[
S_{conocido}=S_c+S_s
\]

\[
S_{conocido}=4.37+2.58
\]

\[
S_{conocido}=6.95\ \text{cm}
\]

El asentamiento total será:

\[
S_T=S_e+S_c+S_s
\]

\[
S_T=S_e+6.95\ \text{cm}
\]

---

# Resultado final

| Resultado | Valor |
|---|---:|
| Número de pilotes | 5 |
| Diámetro | \(0.50\ \text{m}\) |
| Longitud calculada | \(24.39\ \text{m}\) |
| Longitud adoptada | \(25\ \text{m}\) |
| Capacidad individual | \(154.72\ \text{t}\) |
| Capacidad grupal | \(773.62\ \text{t}\) |
| Losa equivalente | \(11.18\times11.18\ \text{m}\) |
| Profundidad equivalente | \(16.67\ \text{m}\) |
| Espesor analizado | \(23.33\ \text{m}\) |
| Esfuerzo superior | \(6.00\ \text{t/m}^2\) |
| Esfuerzo central | \(1.437\ \text{t/m}^2\) |
| Esfuerzo inferior | \(0.630\ \text{t/m}^2\) |
| Esfuerzo promedio | \(2.063\ \text{t/m}^2\) |
| Consolidación primaria | \(4.37\ \text{cm}\) |
| Consolidación secundaria | \(2.58\ \text{cm}\) |
| Asentamiento conocido | \(6.95\ \text{cm}\) |
| Asentamiento total | \(S_e+6.95\ \text{cm}\) |

La longitud de \(25\ \text{m}\) no fue supuesta.

Proviene de exigir \(150\ \text{t}\) por pilote.

**User:** de donde salio el sigmav=0.9lp no era 1.8lp?

**Assistant:** Sí, en la **punta** se usa:

\[
\sigma_v=\gamma_{sat}L_p
\]

\[
\sigma_v=1.8L_p
\]

Pero la fricción actúa sobre todo el fuste.

El esfuerzo aumenta desde cero hasta \(1.8L_p\).

| Posición | Esfuerzo |
|---|---:|
| Cabeza | \(0\) |
| Mitad | \(1.8L_p/2\) |
| Punta | \(1.8L_p\) |

Para el fuste usamos el esfuerzo promedio:

\[
\sigma_{v,prom}
=
\frac{0+1.8L_p}{2}
\]

\[
\sigma_{v,prom}=0.9L_p
\]

También puede verse así:

\[
\sigma_{v,prom}
=
\gamma_{sat}\frac{L_p}{2}
\]

\[
\sigma_{v,prom}
=
1.8\frac{L_p}{2}
\]

\[
\sigma_{v,prom}=0.9L_p
\]

## Uso correcto

Para capacidad por punta:

\[
q=1.8L_p
\]

Para capacidad promedio por fuste:

\[
\sigma_{v,prom}=0.9L_p
\]

El valor \(0.9L_p\) sale de evaluar a media profundidad.

**User:** haz el ejercicio 3 usa un E tipico y v=0.5

**Assistant:** # Ejercicio N.° 3

## Enunciado

Para la edificación anterior, proponer zapatas en las esquinas.

Se requiere:

- Calcular la capacidad de carga.
- Calcular los asentamientos totales en el centro.
- Evaluar el incremento mediante dos métodos.

Usaremos:

1. Método \(2:1\).
2. Método de Boussinesq.
3. Simpson para el esfuerzo promedio.
4. \(E_s=20\ \text{MPa}\).
5. \(\nu_s=0.50\).

El valor de \(E_s\) es típico para un suelo SM.

---

# Datos

| Dato | Valor |
|---|---:|
| Área total | \(125\ \text{m}^2\) |
| Carga aplicada | \(6\ \text{t/m}^2\) |
| Carga total | \(750\ \text{t}\) |
| Cohesión | \(5\ \text{t/m}^2\) |
| Fricción | \(34^\circ\) |
| Peso saturado | \(1.8\ \text{t/m}^3\) |
| Espesor del estrato | \(40\ \text{m}\) |
| \(N_c\) | 42.16 |
| \(N_q\) | 29.44 |
| \(N_\gamma\) | 31.15 |
| \(C_c\) | 0.25 |
| \(P_c\) | \(6\ \text{t/m}^2\) |
| \(C_\alpha\) | 0.002 |
| \(e_0\) | 1.30 |
| \(e_f\) | 0.81 |
| \(E_s\) asumido | \(20\ \text{MPa}\) |
| \(\nu_s\) asumido | 0.50 |

Proponemos:

\[
D_f=1.00\ \text{m}
\]

El enunciado no entrega una profundidad.

---

# Paso 1: Identificar las zapatas

La planta tiene doce esquinas.

Existen dos clases de esquina:

| Tipo | Cantidad | Área aferente |
|---|---:|---:|
| Exterior | 8 | \(6.25\ \text{m}^2\) |
| Interior | 4 | \(18.75\ \text{m}^2\) |

## Verificación del área

\[
A=8(6.25)+4(18.75)
\]

\[
A=50+75
\]

\[
A=125\ \text{m}^2
\]

---

# Paso 2: Cargas sobre las zapatas

## Zapatas exteriores

\[
Q_{ext}=qA_{ext}
\]

\[
Q_{ext}=(6)(6.25)
\]

\[
Q_{ext}=37.50\ \text{t}
\]

## Zapatas interiores

\[
Q_{int}=qA_{int}
\]

\[
Q_{int}=(6)(18.75)
\]

\[
Q_{int}=112.50\ \text{t}
\]

## Verificación

\[
Q_T=8Q_{ext}+4Q_{int}
\]

\[
Q_T=8(37.50)+4(112.50)
\]

\[
Q_T=300+450
\]

\[
Q_T=750\ \text{t}
\]

---

# Paso 3: Capacidad con Terzaghi

Usamos zapatas cuadradas.

La fórmula es:

\[
q_u=
1.3cN_c
+q_0N_q
+0.4\gamma_{sat}BN_\gamma
\]

La sobrecarga en la base es:

\[
q_0=\gamma_{sat}D_f
\]

\[
q_0=(1.8)(1.00)
\]

\[
q_0=1.8\ \text{t/m}^2
\]

Sustituimos los datos:

\[
q_u=
1.3(5)(42.16)
+(1.8)(29.44)
+0.4(1.8)B(31.15)
\]

Calculamos cada parte:

\[
1.3(5)(42.16)=274.04
\]

\[
(1.8)(29.44)=52.992
\]

\[
0.4(1.8)(31.15)B=22.428B
\]

Por tanto:

\[
q_u=327.032+22.428B
\]

La capacidad admisible será:

\[
q_{adm}=\frac{q_u}{3}
\]

---

# Paso 4: Zapatas exteriores

Proponemos:

\[
B=0.70\ \text{m}
\]

Por tanto:

\[
A_z=(0.70)^2
\]

\[
A_z=0.49\ \text{m}^2
\]

## Presión aplicada

\[
q_{aplicada}=\frac{Q_{ext}}{A_z}
\]

\[
q_{aplicada}=\frac{37.50}{0.49}
\]

\[
q_{aplicada}=76.53\ \text{t/m}^2
\]

## Capacidad última

\[
q_u=327.032+22.428(0.70)
\]

\[
q_u=342.73\ \text{t/m}^2
\]

## Capacidad admisible

\[
q_{adm}=\frac{342.73}{3}
\]

\[
q_{adm}=114.24\ \text{t/m}^2
\]

## Verificación

\[
114.24\ \text{t/m}^2>76.53\ \text{t/m}^2
\]

Las zapatas exteriores cumplen.

---

# Paso 5: Zapatas interiores

Proponemos:

\[
B=1.10\ \text{m}
\]

Por tanto:

\[
A_z=(1.10)^2
\]

\[
A_z=1.21\ \text{m}^2
\]

## Presión aplicada

\[
q_{aplicada}=\frac{Q_{int}}{A_z}
\]

\[
q_{aplicada}=\frac{112.50}{1.21}
\]

\[
q_{aplicada}=92.98\ \text{t/m}^2
\]

## Capacidad última

\[
q_u=327.032+22.428(1.10)
\]

\[
q_u=351.70\ \text{t/m}^2
\]

## Capacidad admisible

\[
q_{adm}=\frac{351.70}{3}
\]

\[
q_{adm}=117.23\ \text{t/m}^2
\]

## Verificación

\[
117.23\ \text{t/m}^2>92.98\ \text{t/m}^2
\]

Las zapatas interiores cumplen.

---

# Paso 6: Losa equivalente

Para calcular el asentamiento central, agrupamos las zapatas.

La losa equivalente mantiene el área total.

\[
A_{eq}=125\ \text{m}^2
\]

Usamos una losa cuadrada equivalente:

\[
B_{eq}=L_{eq}=\sqrt{125}
\]

\[
B_{eq}=L_{eq}=11.18\ \text{m}
\]

La presión equivalente es:

\[
q_{eq}=\frac{750}{125}
\]

\[
q_{eq}=6\ \text{t/m}^2
\]

---

# Paso 7: Incremento mediante \(2:1\)

La fórmula es:

\[
\Delta\sigma_z=
\frac{Q}{(B_{eq}+z)(L_{eq}+z)}
\]

Como la losa es cuadrada:

\[
\Delta\sigma_z=
\frac{750}{(11.18+z)^2}
\]

---

# Paso 8: Profundidad del bulbo

El bulbo termina al \(10\%\).

\[
\Delta\sigma_3=0.10(6)
\]

\[
\Delta\sigma_3=0.60\ \text{t/m}^2
\]

Igualamos:

\[
0.60=\frac{750}{(11.18+z_3)^2}
\]

\[
(11.18+z_3)^2=1250
\]

\[
11.18+z_3=35.36
\]

\[
z_3=24.18\ \text{m}
\]

La relación con la base es:

\[
\frac{z_3}{B_{eq}}
=
\frac
…[response truncated]