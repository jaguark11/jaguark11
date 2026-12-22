# Kristian Castrillón

Desarrollo servicios backend y aplicaciones de IA con **Python, FastAPI y SQL**. Me interesa que las aplicaciones puedan explicar cómo clasificaron una solicitud, qué documentos consultaron y qué ocurrió cuando algo falló.

En un proceso administrativo, automaticé el tratamiento de registros con Python y SQL. La tarea pasó de **3 horas a 20 minutos por jornada**.

## Proyectos destacados

### [AgentDesk AI](https://github.com/jaguark11/agentdesk-ai) · Agentes y recuperación documental

El sistema clasifica solicitudes por reglas y recupera políticas internas con TF-IDF. Puede generar respuestas con GPT-4.1 mini y consultar herramientas mediante un servidor MCP de solo lectura. El modo de demostración funciona con documentos ficticios y sin claves de IA.

En una evaluación local de **8 casos sintéticos**, clasificó correctamente 7 de 8 solicitudes y obtuvo **100 % de Recall@3** en la recuperación de documentos. La calidad del texto generado queda fuera de esa evaluación.

### [RelayDesk](https://github.com/jaguark11/relaydesk) · API de soporte

La API asigna solicitudes, controla plazos de atención y conserva un historial de cambios. Las claves de idempotencia evitan que un reintento cree otra solicitud. Las pruebas cubren reintentos simultáneos y conflictos de edición.

### [AI-XRay](https://github.com/jaguark11/ai-xray) · Visión por computador

Proyecto académico de clasificación de radiografías de tórax con ResNet50. Registré los experimentos en MLflow y expuse el modelo mediante una API de inferencia con FastAPI. El repositorio incluye los notebooks y los resultados de evaluación.

## Herramientas

| Área | Tecnologías |
| --- | --- |
| Backend y datos | Python, FastAPI, Pydantic, SQL, SQLite, MySQL, MongoDB |
| IA aplicada | RAG, MCP, OpenAI API, scikit-learn, TensorFlow, MLflow |
| Desarrollo web | JavaScript, TypeScript, React, Node.js |
| Pruebas y entrega | pytest, Playwright, Docker Compose, GitHub Actions |

Estudio Ingeniería Informática en la Universidad Autónoma de Occidente. Hablo español e inglés (B2).
