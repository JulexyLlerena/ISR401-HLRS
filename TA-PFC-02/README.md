# TA-PFC-02 | Ingeniería de Requerimientos

Este directorio contiene la segunda entrega del Proyecto Fin de Curso de la asignatura Ingeniería de Requerimientos (ISR-401), grupo HLRS: elicitación con evidencias, análisis, priorización y casos de uso.

El proyecto propone una aplicación web para apoyar la gestión de un local de manualidades ubicado en Quevedo, Ecuador.

## Integrantes

- Herrera Moran Gilmar Javier
- Llerena Abril Angelina Julexy
- Saltos Tello Joseph Orlando

## Contenido del directorio

```text
TA-PFC-02/
├── datos/
│   └── respuestas_encuesta.csv
├── evidencias/
│   ├── transcripciones PC01 a PC07 (.md)
│   ├── consentimientos anonimizados PC01 a PC07 (.pdf)
│   ├── Acta_Validacion_Anonimizada.pdf
│   ├── Guia de Observación.pdf
│   ├── Observacion_S3_601_PC01_Anonimizada.jpeg
│   └── MANIFIESTO.md
├── figuras/
│   ├── casos_uso_Artifex.png
│   ├── diagrama_contexto.png
│   └── matriz_poder_interes.png
├── instrumentos/
│   ├── Acta_validacion.tex
│   └── Acta_validacion.pdf
├── modelos/
│   ├── casos_uso_Artifex.mdj
│   └── matriz_poder_interes.drawio
├── main.tex
├── main.pdf
├── referencias.bib
└── README.md
```

Los guiones de entrevista, el cuestionario y la guía de observación en blanco se encuentran en [`PFC/E1/instrumentos/`](../PFC/E1/instrumentos/).

## Cambios respecto a la entrega 1

| Apartado | Cambio realizado |
|---|---|
| Introducción y organización | Se actualizaron con las actividades ejecutadas y lo manifestado en el primer contacto. Se retiró la mención a proveedores en la propuesta. |
| Objetivos de negocio | Se indica que las líneas base no se han medido y que las metas son propuestas sujetas a medición. |
| Partes interesadas | Se registró la conformidad de la propietaria y se ajustó la estrategia de participación a lo realizado. |
| Perspectivas del contexto | Se reemplazó la información pendiente por hallazgos con su evidencia. |
| Plan de elicitación y trazabilidad | Se ajustaron los instrumentos y técnicas por parte interesada a lo aplicado. |
| Gestión del proyecto | Se actualizaron los roles, aportes y el cronograma. |
| Análisis crítico y conclusiones | Se actualizaron con los resultados de la elicitación. |
| Declaración de uso de IA y manifiesto | Se actualizaron para la entrega 2. |

Las correcciones hechas sobre la primera entrega se detallan en el [README de la entrega 1](../PFC/E1/README.md).

## Contenido nuevo en la entrega 2

| Apartado | Contenido |
|---|---|
| Ejecución de la elicitación | Sesiones realizadas, 7 entrevistas (propietaria y seis clientes), cuestionario con 15 respuestas y observación no participante. |
| Trazabilidad | Relación entre evidencias y requisitos. |
| Requisitos funcionales | 21 requisitos funcionales candidatos. |
| Análisis de requisitos | 4 conflictos con su resolución, dependencias y completitud. |
| Priorización MoSCoW | 10 *Must*, 9 *Should*, 2 *Could* y las capacidades *Won't*. |
| Casos de uso | Diagrama general y 3 casos de uso detallados. |

## Compilación del documento

**Archivo principal:** `main.tex`. **Compilador:** `pdfLaTeX` y BibTeX.

**Dependencias:** distribución LaTeX (TeX Live, MiKTeX o MacTeX), soporte de idioma español y el estilo `IEEEtran`. En Ubuntu o Debian:

```bash
sudo apt install texlive-latex-extra texlive-lang-spanish texlive-fonts-recommended texlive-publishers
```

Clonar y compilar, en este orden:

```bash
git clone https://github.com/JulexyLlerena/ISR401-HLRS.git
cd ISR401-HLRS/TA-PFC-02
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

El archivo generado es `main.pdf`.

## Evidencias y privacidad

Las evidencias publicadas están anonimizadas. Los audios y los consentimientos firmados de esta entrega se subieron a la misma carpeta institucional privada que se compartió anteriormente con el docente en la entrega 1. El archivo [`evidencias/MANIFIESTO.md`](evidencias/MANIFIESTO.md) registra fecha, duración y huella SHA-256.
