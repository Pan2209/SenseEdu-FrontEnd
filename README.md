SenseEdu FrontEnd

📖 Descripción
SenseEdu es un proyecto de aprendizaje del sistema de escritura Braille basado en hardware y software abierto.  
Este repositorio contiene el frontend desarrollado con Angular + Ionic + Capacitor, encargado de la interfaz gráfica y la interacción del usuario con el sistema.  

El objetivo es ofrecer una plataforma accesible, replicable y fácil de usar para estudiantes, docentes y makers interesados en la enseñanza del Braille.

---

🚀 Características principales
- Interfaz móvil y web construida con Ionic/Angular.  
- Integración con Capacitor para acceso a funcionalidades nativas.  
- Comunicación con el backend/dispositivo (ESP32) para recibir y enviar datos.  
- Diseño modular y escalable, pensado para educación inclusiva.  
- Código abierto y documentado para facilitar la replicación.

---

🛠️ Tecnologías utilizadas
- Angular (framework principal)  
- Ionic (UI y componentes móviles)  
- Capacitor (integración con funciones nativas)  
- TypeScript (lenguaje principal)  
- HTML/CSS (estructura y estilos)  

---

📂 Estructura del proyecto
SenseEdu-FrontEnd/
│
├── src/                # Código fuente principal
│   ├── app/            # Módulos y componentes Angular
│   ├── assets/         # Recursos estáticos
│   └── environments/   # Configuración de entornos
│
├── android/            # Proyecto Android generado por Capacitor
├── capacitor.config.ts # Configuración Capacitor
├── angular.json        # Configuración Angular
├── ionic.config.json   # Configuración Ionic
└── package.json        # Dependencias y scripts

---

⚙️ Instalación y ejecución

Requisitos previos:
- Node.js (>= 18.x)  
- Angular CLI  
- Ionic CLI  
- Git  

Pasos:
1. Clonar el repositorio:
   git clone https://github.com/Pan2209/SenseEdu-FrontEnd.git
   cd SenseEdu-FrontEnd

2. Instalar dependencias:
   npm install

3. Ejecutar en modo desarrollo:
   ionic serve

4. Compilar para producción:
   ionic build

5. Integrar con Capacitor (ejemplo Android):
   npx cap add android
   npx cap sync
   npx cap open android

---

📱 Uso
- Al iniciar la aplicación, el usuario puede interactuar con la interfaz para aprender Braille.  
- El sistema se conecta con el hardware (ESP32) que detecta las combinaciones de puntos braille y envía la información al frontend.  
- La aplicación muestra retroalimentación visual y sonora para reforzar el aprendizaje.  

---

🤝 Contribución
1. Haz un fork del repositorio.  
2. Crea una rama para tu feature o fix:  
   git checkout -b mi-feature

3. Realiza tus cambios y haz commit:  
   git commit -m "Agrego nueva funcionalidad"

4. Haz push a tu rama:  
   git push origin mi-feature

5. Abre un Pull Request.  

---

📜 Licencia
Este proyecto está bajo la licencia MIT, lo que permite su uso, modificación y distribución con fines educativos y de investigación.

---

👥 Autores
- Miguel (Pan2209) – Arquitectura, desarrollo y documentación.  
- Colaboradores y comunidad open-source.  
