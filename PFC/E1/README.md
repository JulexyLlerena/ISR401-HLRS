# TA-PFC-E1 | Ingeniería de Requerimientos

Este directorio contiene los archivos de la primera entrega del Proyecto Fin de Curso (TA-PFC-E1) de la asignatura Ingeniería de Requerimientos (ISR-401), correspondiente al grupo HLRS.

## Contenido del directorio

```text
E1/
├── etica/
├── evidencias/
│   ├── Carta_Aceptación _Anonimizada.pdf
│   ├── Registro_Primer_Contacto.pdf
│   ├── MANIFIESTO.md
│   └── capturas del uso de herramientas de IA
├── figuras/
│   ├── diagrama_contexto.png
│   └── matriz_poder_interes.png
├── instrumentos/
│   ├── Cuestionario.pdf
│   ├── Guia_observacion.tex
│   ├── Guia_observacion.pdf
│   ├── Guion_Entrevista.tex
│   ├── Guion_Entrevista.pdf
│   ├── guion_entrevista_clientes.tex
│   └── guion_entrevista_clientes.pdf
├── modelos/
│   ├── diagrama-contexto.drawio
│   └── matriz_poder_interes.drawio
├── main.tex
├── main.pdf
├── referencias.bib
└── README.md
```

## Instrumentos de elicitación

Los instrumentos se encuentran en la carpeta `instrumentos/`. No se incluyen completos dentro del documento principal porque, según la indicación del docente, si exceden las páginas permitidas pueden entregarse en una carpeta aparte.

## Cambios incorporados en esta versión

| Apartado | Cambio realizado |
|---|---|
| Problema de la organización | Se precisó a partir de lo manifestado por la propietaria sobre las dificultades para dar seguimiento a pedidos personalizados, abonos y entregas debido a que la información se encuentra distribuida entre WhatsApp y un cuaderno. |
| Objetivos de negocio | Se reformularon para medir resultados del establecimiento relacionados con la consulta de pedidos, la confirmación de estados y entregas, y las inconsistencias en abonos y pagos. Las líneas base deben medirse con la propietaria y las metas propuestas deben validarse. |
| Partes interesadas | Se revisó su identificación y se aclaró que WhatsApp y las redes sociales son canales de comunicación, no partes interesadas. |
| Perspectivas del contexto | Se incorporaron las ocho perspectivas: uso, sujeto, TI, desarrollo, negocio, innovación, sociedad y técnica. |
| Carta de aceptación | Se corrigió su fecha. |
| Consentimiento informado | Mantiene la fecha 17/11/2026, anterior al primer contacto registrado (20/11/2026). |
| Técnicas de elicitación | Se resumió la selección de técnicas mediante una tabla con la fuente de información y su justificación. |
| Cronograma de sesiones | Se organizaron las fechas, duración, participantes y técnicas previstas, diferenciando la actividad realizada de las planificadas. |
| Instrumentos | Se incorporó el guion de entrevista dirigido a clientes frecuentes, junto con sus archivos fuente LaTeX y PDF. |
| Análisis crítico | Se ajustó para reflejar el problema comunicado por la propietaria, la reformulación de los objetivos y el estado de las actividades de elicitación. |

## Aspectos que permanecen pendientes o sin modificar

| Aspecto | Estado |
|---|---|
| Líneas base de los objetivos | Pendientes de obtener mediante medición con la propietaria. |
| Actividades de elicitación | El primer contacto del 20/11/2026 consta como realizado. El cuestionario, la observación y las entrevistas restantes se mantienen como actividades planificadas. |
| Partes interesadas | Hay cinco identificadas; falta completar el mínimo de ocho. |
| Gestión del proyecto | Se conservaron el cronograma general, el plan de comunicación y el registro de riesgos. |
| Otras secciones | Se conservaron la introducción, la descripción de la organización, la visión, el alcance, las restricciones, las referencias bibliográficas y las conclusiones. |

## Compilación del documento

Se requiere una distribución LaTeX con `pdfLaTeX`, BibTeX y el estilo bibliográfico `IEEEtran`.

Desde este directorio, ejecutar:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

El archivo generado es `main.pdf`. Si se modifica `main.tex` o `referencias.bib`, se recomienda ejecutar nuevamente la secuencia completa.

## Recursos editables

- Las fuentes LaTeX de los guiones de entrevista y de la guía de observación se encuentran en `instrumentos/`.
- Los diagramas editables se encuentran en `modelos/` y pueden abrirse con Draw.io o diagrams.net.
- Los archivos de apoyo del apartado ético se encuentran en `etica/`.
- Las evidencias y su registro se encuentran en `evidencias/`.
