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

Conceptos clave:
- Transductor  
- Señal analógica  
- Ancho de banda  
- Digitalización  
- Sistemas de información médica  

---

# La información médica

- La medicina es una práctica científica.  
- Toma decisiones informadas basadas en datos cuantificables y medibles.  

## Conceptos clave
- **Dato**: unidad básica sin procesar  
- **Información**: dato interpretado con contexto  
- **Conocimiento**: información utilizada para toma de decisiones  

## Tipos de información médica
- Historiales clínicos  
- Diagnóstico  
- Tratamiento  
- Medicación  
- Resultados  

## Sistemas asociados
- EHR (Electronic Health Record)  
- EMR (Electronic Medical Record)  

---

# Redes de información

Las redes permiten que la información trascienda en tiempo y espacio.

## Funciones:
- Transporte de información  
- Almacenamiento  
- Procesamiento automatizado  

## Conceptos clave
- **Latencia**: tiempo de transmisión  
- **Throughput**: tasa efectiva de datos  
- **Disponibilidad**: acceso continuo al sistema  
- **Interoperabilidad**: capacidad de sistemas distintos de comunicarse  

---

# Procesos fundamentales

## Representación
- Definir cómo se representa la información  

Incluye:
- Formato físico  
- Sensibilidad  
- Resolución  

## Conceptos clave
- **Resolución**: mínima variación detectable  
- **Precisión**: cercanía al valor real  
- **Exactitud**: consistencia de medición  
- **Cuantización**: discretización en niveles  

---

## Adquisición
- La señal es la unidad mínima de información  

## Conceptos clave
- **Sensor**: detecta magnitud física  
- **Transductor**: convierte energía  
- **Ruido**: perturbación no deseada  
- **Relación señal-ruido (SNR)**  

Principios físicos:
- Eléctricos  
- Térmicos  
- Ópticos  
- Mecánicos  

---

## Transducción
- Conversión de magnitudes físicas a señales  

## Conceptos clave
- **Linealidad**  
- **Sensibilidad del transductor**  
- **Rango dinámico**  

Dominios:
- Tiempo  
- Espacio  
- Frecuencia  

---

## Ejemplos de señales médicas
- **1D**: ECG, EEG, EMG  
- **2D**: Rayos X, Ultrasonido  
- **3D**: MRI  

## Conceptos clave
- **Señales determinísticas vs aleatorias**  
- **Señales estacionarias vs no estacionarias**  

---

## Presentación
- Basada en percepción humana  

## Conceptos clave
- **Visualización**: mapping de datos a gráficos  
- **Escalas de color (colormap)**  
- **Contraste**  

### Tendencia:
- Analógico → en disminución  
- Digital → estándar actual  

---

## Comunicación
- Basada en formato digital  

## Conceptos clave
- **Codificación**  
- **Compresión (lossy / lossless)**  
- **Protocolos (TCP/IP, DICOM)**  
- **Seguridad (cifrado, autenticación)**  

Uso de:
- PACS (Picture Archiving and Communication System)  

---

# Red de computadoras subyacente

- Soporte de sistemas médicos  

## Componentes:
- Nodos  
- Medios de transmisión  

## Conceptos clave
- **Topologías de red**  
- **Modelo OSI**  
- **Protocolos de comunicación**  

---

# El transductor

- Dispositivo que transforma energía  

## Tipos:
- Entrada: energía → señal eléctrica  
- Salida: señal eléctrica → otra forma de energía  

## Conceptos clave
- **Efecto piezoeléctrico**  
- **Impedancia acústica**  
- **Acoplamiento de energía**  

---

## Ejemplo: Transductor de ultrasonido
- Emite y recibe ondas mecánicas  
- Convierte información en señal eléctrica  

## Conceptos clave
- **Frecuencia central**  
- **Resolución axial y lateral**  
- **Atenuación**  

Elemento clave:
- Cristales piezoeléctricos  

---

# Señal analógica

- Definida en tiempo continuo  

## Tipos:
- Continua (DC)  
- Alterna (AC)  

## Conceptos clave
- **Frecuencia**  
- **Amplitud**  
- **Fase**  

## Ejemplos:
- Sonido  
- Luz  
- Temperatura  
- Corriente  

---

# Digitalización de señales

## Proceso:
1. Muestreo  
2. Cuantización  
3. Codificación  

## Conceptos clave
- **Teorema de Nyquist**  
- **Frecuencia de muestreo**  
- **Alias**  

---

# Ancho de banda de una señal

Concepto: rango de frecuencias donde la señal tiene energía significativa.

## Tipos

### 1. RMS
- Relacionado con la desviación estándar espectral  

### 2. Equivalente rectangular
- Área equivalente del espectro  
- También llamado *noise bandwidth*  

### 3. Criterio -3 dB
- Frecuencia donde la potencia cae al 50%  

### 4. Ancho de banda fraccional
- Proporción de energía contenida  

## Conceptos clave
- **Espectro de potencia S(f)**  
- **Densidad espectral**  
- **Filtro pasabanda**  

---

# Cloud Computing

## Definición
Entrega de recursos de TI bajo demanda vía Internet.

## Características
- Escalabilidad  
- Pago por uso  
- Acceso remoto  

---

## Modelos de servicio

- **SaaS**: software listo para usar  
- **PaaS**: entorno de desarrollo  
- **IaaS**: infraestructura virtual  

## Conceptos clave
- **Virtualización**  
- **Elasticidad**  
- **Multi-tenancy**  

---

# Sistema operativo

- Gestiona recursos del hardware  

## Funciones:
- Gestión de memoria  
- Gestión de procesos  
- Gestión de dispositivos  

## Conceptos clave
- **Kernel**  
- **Drivers**  
- **Interfaz usuario (CLI / GUI)**  

---

## Sistema operativo como gestor

- Permite ejecución concurrente  
- Abstrae hardware  

## Conceptos clave
- **Multitarea**  
- **Planificación (scheduling)**  
- **Sincronización**  

---

# Linux y distribuciones

- Basado en núcleo Linux  

## Ejemplos:
- Ubuntu  
- Fedora  
- Linux Mint  
- Raspbian  

## Conceptos clave
- **Software libre**  
- **Distribución (distro)**  
- **Gestión de paquetes**  

---

# Referencias
- Null & Lobur (2014)  
- Scholtz (1972)  
- Recursos web sobre cloud computing  