# Clase 01: INFORMACIÓN MÉDICA Y DATOS

## [1IBM07] Protocolos y Telecomunicaciones

---

# Unidad 1 - Información médica y datos

## Introducción
**Información médica y datos**  
- Representación  
- Adquisición  
- Presentación  
- Comunicación  

La información médica se construye a partir de señales físicas que son capturadas, procesadas y utilizadas para la toma de decisiones clínicas.

---

# La información médica

- La medicina es una práctica científica basada en evidencia.  
- La toma de decisiones se fundamenta en datos medibles y verificables.

## Marco conceptual
- **Dato**: medición aislada (ej. temperatura = 37°C)  
- **Información**: dato interpretado en contexto clínico  
- **Conocimiento**: integración de información para diagnóstico o tratamiento  

## Tipos de información médica
- Historiales clínicos  
- Diagnóstico  
- Tratamiento  
- Medicación  
- Resultados  

---

# Redes de información

Las redes permiten que la información trascienda en tiempo y espacio.

## Fundamento teórico
Una red es un sistema de interconexión que permite la transmisión de señales entre nodos mediante un medio físico o lógico.

## Funciones:
- Transporte de información  
- Almacenamiento  
- Procesamiento automatizado  

---

# Procesos fundamentales

## Representación

La representación define cómo una magnitud física o fenómeno es codificado en una forma manipulable.

### Fundamento teórico
Toda representación implica:
- **Modelo**: abstracción de la realidad  
- **Codificación**: asignación de símbolos o valores  
- **Resolución**: nivel de detalle  

Una mala representación implica pérdida de información relevante.

---

## Adquisición

Proceso mediante el cual una magnitud física es convertida en una señal medible.

### Fundamento teórico
- La señal es una **función de una o más variables independientes** (tiempo, espacio).  
- La adquisición está limitada por:
  - ruido  
  - resolución del sensor  
  - condiciones físicas  

---

## Transducción

Proceso físico de conversión de energía de una forma a otra.

### Fundamento teórico
Un transductor cumple:
- Principio físico de conversión (ej. piezoelectricidad)  
- Transferencia de energía  
- Generación de una señal proporcional a la magnitud original  

---

## Ejemplos de señales médicas

- **1D**: ECG, EEG, EMG  
- **2D**: Rayos X, Ultrasonido  
- **3D**: MRI  

### Fundamento teórico
Las señales pueden modelarse como:
- determinísticas o aleatorias  
- continuas o discretas  
- estacionarias o no estacionarias  

---

## Presentación

Transformación de datos en una forma perceptible para el usuario.

### Fundamento teórico
La presentación implica:
- **Mapeo**: datos → representación visual/auditiva  
- **Percepción humana**: limitada en resolución y rango dinámico  
- **Interpretabilidad**: claridad en la visualización  

---

## Comunicación

Transferencia de información entre sistemas.

### Fundamento teórico
Toda comunicación requiere:
- **Emisor**  
- **Canal**  
- **Receptor**  

Y está afectada por:
- ruido  
- interferencia  
- limitaciones de ancho de banda  

---

# Red de computadoras subyacente

Infraestructura que soporta los sistemas de información médica.

### Fundamento teórico
Una red se modela como un grafo:
- nodos (dispositivos)  
- enlaces (canales de comunicación)  

El rendimiento depende de:
- capacidad del canal  
- latencia  
- confiabilidad  

---

# El transductor

Dispositivo que convierte energía de un dominio físico a otro.

### Fundamento teórico
- Basado en leyes físicas (ej. efecto piezoeléctrico)  
- Tiene características:
  - sensibilidad  
  - rango dinámico  
  - respuesta en frecuencia  

---

## Ejemplo: Transductor de ultrasonido

- Emite ondas mecánicas  
- Recibe ecos reflejados  
- Convierte energía acústica en eléctrica  

### Fundamento teórico
- Basado en **propagación de ondas**  
- Interacción con tejidos:
  - reflexión  
  - refracción  
  - atenuación  

---

# Señal analógica

Señal definida en tiempo continuo y con amplitud continua.

### Fundamento teórico
Una señal analógica puede expresarse como:
- función continua \( x(t) \)

Propiedades:
- amplitud  
- frecuencia  
- fase  

---

# Digitalización de señales

Proceso de convertir una señal analógica en digital.

## Etapas:
1. Muestreo  
2. Cuantización  
3. Codificación  

### Fundamento teórico
- El muestreo convierte tiempo continuo → discreto  
- La cuantización convierte amplitud continua → discreta  

---

## Teorema de muestreo (Nyquist)

:contentReference[oaicite:0]{index=0}

Si no se cumple:
- ocurre aliasing (distorsión irreversible)

---

# Ancho de banda de una señal

Rango de frecuencias donde la señal tiene energía significativa.

### Fundamento teórico
El ancho de banda está directamente relacionado con:
- la cantidad de información  
- la capacidad de transmisión  

---

## Interpretaciones

- **Espectral**: soporte de \( S(f) \)  
- **Energética**: región donde se concentra la energía  
- **Operativa**: rango útil para un sistema  

---

## Tipos

### -3 dB
- Punto donde la potencia cae al 50%  

### RMS
- Medida basada en dispersión espectral  

### Equivalente rectangular
- Aproximación energética  

---

# Cloud Computing

Modelo de provisión de recursos computacionales bajo demanda.

### Fundamento teórico
Se basa en:
- virtualización  
- abstracción de hardware  
- acceso remoto  

---

# Sistema operativo

Software que administra recursos del sistema.

### Fundamento teórico
Actúa como intermediario entre:
- hardware  
- aplicaciones  

Funciones:
- gestión de procesos  
- gestión de memoria  
- control de dispositivos  

---

# Sistema operativo como gestor

### Fundamento teórico
El sistema operativo resuelve:
- concurrencia  
- asignación de recursos  
- aislamiento entre procesos  

---

# Linux y distribuciones

Sistema basado en núcleo Linux.

### Fundamento teórico
- arquitectura modular  
- software libre  
- adaptabilidad a distintos sistemas  

---

# Referencias
- Null & Lobur (2014)  
- Scholtz (1972)  