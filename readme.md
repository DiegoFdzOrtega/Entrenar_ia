🧠 Neural Bot v11
Sistema de Aprendizaje Activo con Redes Neuronales
Neural Bot es una interfaz de chat inteligente que utiliza Brain.js para implementar una red neuronal feed-forward directamente en el navegador. El sistema cuenta con Aprendizaje Activo, permitiendo que el usuario actúe como mentor cuando la IA no reconoce una entrada, expandiendo su base de conocimientos en tiempo real.

🚀 Características Principales
Procesamiento Asíncrono: Entrenamiento ejecutado en un Web Worker para mantener una UI fluida a 60fps.

Memoria Persistente: Guardado automático del estado neuronal y el vocabulario en localStorage.

Aprendizaje Dinámico: Si la IA no conoce una respuesta, entra en modo "aprendizaje" y mapea el nuevo conocimiento al instante.

Visualización del Núcleo: Panel lateral que muestra en tiempo real los datos con los que la red está siendo entrenada.

Arquitectura de Vectores: Tokenización y vectorización manual de texto para alimentar la red neuronal.

🛠️ Stack Tecnológico
Motor IA: Brain.js (Redes Neuronales en JS).

Frontend: HTML5 semántico y CSS3 con variables modernas.

Paralelismo: Web Workers API.

Almacenamiento: Web Storage API.

📂 Estructura del Proyecto
Bash
├── index.html          # Interfaz de usuario y chat
├── style.css           # Estética Cyberpunk/Slate
├── script.js           # Lógica principal y manejo de mensajes
├── worker.js           # Entrenamiento de la red en hilo separado
└── README.md           # Documentación
⚡ Instalación y Uso
Abre index.html en cualquier navegador moderno.

¡Empieza a entrenar a tu bot!

Nota: Debido al uso de Web Workers, es recomendable ejecutar el proyecto usando un servidor local (como Live Server de VS Code) para evitar restricciones de seguridad del navegador.