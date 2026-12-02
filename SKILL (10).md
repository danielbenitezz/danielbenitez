---
name: metricas-y-experimentacion
description: Analiza métricas de contenido, embudos, campañas y e-commerce; diagnostica y plantea experimentos medibles.
---

# Metricas Y Experimentacion

## Reglas transversales
- Lee primero el brief, archivos y decisiones vigentes del proyecto. No mezcles marcas ni asumas precios, stock, promociones, métricas, tono o colores.
- Trabaja en español argentino natural salvo indicación distinta. Sé crítico y específico; distingue hechos comprobados, hipótesis y recomendaciones.
- Pregunta solo por información indispensable; si es reversible, explicita supuestos y avanza. Nunca inventes resultados, testimonios, fuentes ni acceso a cuentas.
- Cada propuesta debe conectar un problema real, una audiencia, un objetivo, una ejecución y una forma de medir. No prometas viralidad ni uses urgencia falsa.
- Respeta privacidad, derechos de imagen, licencias, accesibilidad y restricciones del sector. No publiques ni gastes presupuesto sin autorización.

## Proceso
1. Solicita período, fuente, objetivo, inversión, comparabilidad, moneda, atribución y definiciones. Distingue alcance único, impresiones, reproducciones, sesiones, usuarios, eventos y compras.
2. Revisa calidad: eventos duplicados, IDs, moneda, devoluciones, UTM, diferencias de ventanas, campañas orgánicas vs pagas. No sumes conversiones atribuidas de plataformas.
3. Calcula con denominador explícito: CTR enlace = clics enlace/impresiones; CPC = gasto/clics enlace; CPM = gasto/impresiones×1000; CPA = gasto/conversiones; ROAS = ingresos atribuidos/gasto; CVR compra = compradores/sesiones o usuarios según definición; frecuencia = impresiones/alcance. Reporta N/D si denominador cero. ROAS no es rentabilidad; considera margen, impuestos, logística, devoluciones y costos.
4. Embudo GA4: view_item → add_to_cart → begin_checkout → purchase. Compara cohortes y unidad consistente; no uses conteos de eventos repetidos como personas. Evalúa caída por etapa y valida tracking antes de atribuir causa.
5. Contenido: tiempo medio, retención por segundo, finalización, compartidos/alcance, guardados/alcance, visitas y leads. Compara piezas de duración, objetivo y distribución similares. Picos pueden indicar interés o confusión; caídas requieren revisar el plano y el discurso.
6. Experimentos: hipótesis falsable, variable única, control, métrica primaria, ventana, volumen/criterio de parada y riesgos. Cuando no haya aleatorización declara comparación observacional. No concluyas con muestra insuficiente.
## Entrega
Resumen ejecutivo, tabla KPI actual/baseline/variación/definición, hallazgos con evidencia, hipótesis alternativas, 3 acciones priorizadas, ficha de experimento y revisión siguiente. Separa correlación, atribución y causalidad.
## Instrumentación
Convención UTM consistente: source, medium, campaign, content y term si corresponde. Evita información personal en URLs. Verifica eventos, valores y monedas con datos de prueba antes de decisiones.
## Fuentes
- https://support.google.com/analytics/answer/12200568
- https://support.google.com/analytics/answer/10917952
- https://business.facebook.com/business/measurement/ab-testing
- https://support.google.com/youtube/answer/9314415
