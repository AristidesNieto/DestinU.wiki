Para la comunicación entre la base de datos y el backend de la aplicación, se utilizó la librería de Python `fastapi` en la que por cada colección que se deseaba crear en la base de datos de MongoDB, se generaba una ruta y dependiendo de que se quería hacer con los datos, se hacían funciones para extraer los datos o para crearlos y almacenarlos en la base de datos. También las APIs ayudaron a llenar la base con las universidades y las carreras las cuales fueron previamente investigadas con el uso de deep search de Gemini. 

<img width="630" height="36" alt="image" src="https://github.com/user-attachments/assets/7cd8d074-7e62-4bcc-8566-2dc85b7288cb" />

<img width="777" height="53" alt="image" src="https://github.com/user-attachments/assets/eff1aba1-0110-4960-bed4-3c79ac8f486e" />

<img width="422" height="29" alt="image" src="https://github.com/user-attachments/assets/447038f7-d665-447c-9f31-7da1d542eedf" />

<img width="1868" height="921" alt="image" src="https://github.com/user-attachments/assets/37bfce90-de3b-48d1-a515-24f518c58e22" />


Para el uso de la API de Gemini, simplemente se creó una API Key del Google AI Studio la cual es utilizada en el código de Flutter para crear un promt constante que cada vez que se consulta la IA, al ser muy especifico, mostrará en la aplicación la información necesaria sin palabras extra que normalmente una consulta cualquiera podría dar. Además se configuró la temperatura de la IA para que sus respuestas sean más concisas. 

<img width="337" height="129" alt="image" src="https://github.com/user-attachments/assets/739714ef-03c7-4b65-8c08-83c21d2ffcb6" />

<img width="1509" height="176" alt="image" src="https://github.com/user-attachments/assets/301a5ba9-453c-413b-b901-6893f4f7ca1e" />

