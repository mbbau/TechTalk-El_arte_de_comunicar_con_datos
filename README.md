# Tech Talk: 🎨 El Arte de Comunicar con Datos

Bienvenido al repositorio oficial de la Tech Talk "El arte de comunicar con datos", presentada en Exomindset.

El objetivo de este espacio es centralizar todos los recursos, referencias bibliográficas, código en Python y ejemplos prácticos que utilizamos durante la charla para transformar gráficos estándar en herramientas de decisión estratégica.

## 👨‍💻 Sobre el autor

Hola, soy Matias, Data Analyst y BI Developer. Mi enfoque principal es tender un puente entre los datos crudos y las decisiones de negocio, asegurando que cada visualización o dashboard no solo muestre números, sino que cuente una historia clara, precisa y accionable.

# 💡 Buenas Prácticas: De los Datos a la Historia

Durante la presentación, exploramos principios fundamentales para mejorar nuestra comunicación visual. Antes de crear cualquier gráfico, debemos considerar:

* **La Regla 3-30-300**: Diseñar visualizaciones que capturen la atención en 3 segundos, den contexto en 30 segundos y permitan un análisis profundo si el usuario le dedica 300 segundos (5 minutos).
* **Maximizar el Data-Ink Ratio**: Eliminar cualquier elemento visual (cuadrículas pesadas, bordes, leyendas redundantes) que no aporte directamente a la comprensión del dato.
* **Uso Estratégico del Color**: Abandonar las paletas por defecto y utilizar el color para dirigir la atención (ej: semáforos de riesgo) y agrupar conceptos.
* **UtilizarAnotaciones y Subtítulos (Callouts)**: Explicar el "qué" y el "por qué" directamente en el gráfico para reducir la carga cognitiva de la audiencia.
* **Conocer a la Audiencia**: Adaptar el lenguaje y la visualización al usuario final (ej: evitar tecnicismos analíticos cuando hablamos con áreas de Bienestar o Recursos Humanos).

# 📊 Casos de Estudio Prácticos
A continuación, analizamos dos ejemplos reales de una encuesta interna (Pulse Survey) para aplicar nuestros principios de diseño.

## **Caso 1: Evolución del Sentimiento Organizacional**
Analizamos cómo fluye el bienestar del equipo a lo largo de los meses.

* **❌ Antes**: ![Sentiment-bar-chart]({6619B466-3479-4CBF-849E-350EDBA61B7C}.png)

* **🔍 Análisis del problema**: El gráfico original utilizaba bar charts, que no conectaban los sentimientos entre una encuesta y la siguiente, como así tampoco permitian tener una nocion clara del estado general en terminos de sentimientos positivos y/o negativos, y sus combinaciones. Además, al tener una gran variedad de sentimientos al mismo tiempo, esto dificultaba la legibilidad del gráfico final.

* **✅ Después**: ![Streamchart](image.png)

    **La mejora**: Agrupamos a los usuarios por su "salud emocional" (Saludable, Mixed Feelings, Crítico) aplicando una paleta de semáforo. Añadimos un subtítulo descriptivo, cuadros de ejemplos de sentimientos para RRHH y una anotación (callout) explicando que el grosor representa el volumen total de participación.

## **Caso 2: Nivel de Satisfacción en Proyectos**
Evaluamos cómo se sienten los Exominders respecto a los proyectos que tienen asignados.

* **❌ Antes**: ![projects-pie-charts]({979C6266-35C0-47E2-A36F-AA1FB580B19F}.png)

* **🔍 Análisis del problema**: Utilizar dos gráficos de torta (Pie Charts) para comparar resultados entre diferentes períodos es una práctica que genera altísima carga cognitiva. Al cerebro humano le resulta muy difícil comparar ángulos y áreas entre dos círculos separados. A esto se le suma el uso de una escala numérica del 1 al 10, lo que obligaba al espectador a buscar el color en la leyenda y luego "traducir" mentalmente qué significaba ese número. Además, al no mantener el orden de los diferentes resultados, esto dificultaba aún más entender y visualizar cómo evoluciona esta variable en el tiempo.

* **✅ Después**: ![comparison-bar-chart]({E8AFF3E1-8E64-46DC-ADD1-291DC92CA783}.png)

    **La mejora**: Reemplazamos los números fríos por etiquetas semánticas claras ("Apasionado/a", "Satisfecho/a", etc.). Eliminamos las líneas de cuadrícula innecesarias e integramos la leyenda directamente en los colores del subtítulo, guiando la lectura hacia la conclusión principal del análisis.

# 📚 Referencias y Lecturas Recomendadas
Este material se construyó sobre las bases de excelentes autores y referentes de la industria. Te invito a profundizar en los siguientes artículos:

[Introducing the 3-30-300 rule for better reports - SQLBI](https://www.sqlbi.com/articles/introducing-the-3-30-300-rule-for-better-reports/)

[The balance between data and context - Claus O. Wilke](https://clauswilke.com/dataviz/balance-data-context)

[Data Visualization best practices for Power BI reports - Tabular Editor Blog](https://tabulareditor.com/blog/data-visualization-best-practices-for-power-bi-reports)

[How Dashboard design helps you make better semantic models - Tabular Editor Blog](https://tabulareditor.com/blog/how-dashboard-design-helps-you-make-better-semantic-models)

[Choosing a good chart (PDF) - Extreme Presentation](https://extremepresentation.com/wp-content/uploads/choosing-a-good-chart-09-1.pdf)

[Storytelling wiht Data - Cole Nussbaumer Knaflic](https://www.storytellingwithdata.com/)