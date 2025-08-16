Telecom X — Análisis de Evasión de Clientes (Churn)

Descripción
Este repositorio contiene el análisis exploratorio de churn para Telecom X.  
Se extraen datos desde una API (JSON), se realiza un ETL reproducible y un EDA con visualizaciones e insights para orientar estrategias de retención.

Contenido
- `Notebook Colab`: contiene la extracción, limpieza, creación de variables y análisis.
- `Informe final`: incluido al final del notebook (secciones: Introducción, ETL, EDA, Conclusiones y Recomendaciones).

Datos
- Fuente: JSON público (GitHub) con datos de clientes, servicios y estado de churn.
- Estructura: campos anidados aplanados con `pandas.json_normalize`.

Requisitos
- Python 3.x  
- Librerías: `pandas`, `numpy`, `matplotlib`, `requests` (Colab ya las incluye).

Cómo ejecutar (en Google Colab)
1. Abrir el notebook en Colab.
2. Ejecutar las celdas en orden:
   - Bloque 1–2: Carga desde API y aplanado.
   - Bloque 3–4: Exploración y chequeos de inconsistencia.
   - Bloque 4.1: Correcciones (limpieza).
   - Bloque 5: Crear `Cuentas_Diarias`.
   - Bloque 6–9: Análisis descriptivo, distribución de churn y análisis por variables.
   - Bloque 10: Informe final.
3. (Opcional) Guardar resultados intermedios a CSV.

Resultados Clave (resumen)
- Tasa global de churn: ...%
- Variables con mayor relación con churn: tipo de contrato, método de pago, tenure.
- Variable derivada: `Cuentas_Diarias = facturación_mensual / 30`.

Licencia
Uso académico/educativo.
