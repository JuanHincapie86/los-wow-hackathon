# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
los-wow-hackathon

## Integrantes
Joseph Lerma
Juan Jose Hincapie
Alejandro Luna

## App en PartyRock
Brújula Académica - https://partyrock.aws/u/JuanJoseHincapie/LB1mngokmTdz/Brujula-Tulua%3A-Plan-de-Permanencia-Universitaria

## Problema
En la Universidad del Valle sede Tuluá, muchos estudiantes de primeros semestres abandonan la carrera por razones que se podrían atender a tiempo: pierden una materia básica, no les alcanza para el transporte, trabajan y estudian, viajan desde otros municipios o no logran adaptarse a la vida universitaria.

- *A quién le pasa:* a estudiantes de primer a tercer semestre. En 2024 la sede tenía 2.125 estudiantes, y el 86 % venía de estratos 1 y 2 ([MinEducación, 2024](https://www.mineducacion.gov.co/1780/w3-article-422274.html)). La sede funciona a capacidad completa en la jornada nocturna, donde estudia buena parte de quienes trabajan.
- *Por qué pasa:* un estudio sobre las ingenierías y tecnologías de la sede identifica los problemas de adaptación, la desorientación vocacional y las dificultades familiares como factores de deserción en los primeros semestres ([Bedoya, UNAD](https://repository.unad.edu.co/jspui/bitstream/10596/6354/3/1116235371.pdf)).
- *Lo que vimos en el evento:* [FRASE REAL Y TEXTUAL de un estudiante entrevistado, con su semestre/programa y sin nombre].
- *Qué le ayudaría:* la sede ya ofrece apoyos (Bienestar, monitorías, apoyos socioeconómicos), pero el estudiante en riesgo casi nunca sabe cuál le sirve, qué pedir ni cómo encajarlo en un horario de clase, trabajo y bus. Necesita detectar su riesgo a tiempo y tener un plan concreto antes de los parciales.
## Cómo funciona

1. *Lo que ingresa la persona:*
   - *Mi situación:* semestre, programa, municipio y tiempo de viaje, trabajo, materias que le preocupan, situación económica y cómo se siente.
   - *Mi semana:* su horario de clases, trabajo y viajes.
2. *Lo que hace la IA:* encadena cuatro widgets de generación de texto que se alimentan entre sí:
   - *Semáforo de permanencia:* evalúa 5 dimensiones de riesgo (académica, económica, tiempo y transporte, adaptación, bienestar emocional), con una justificación basada en lo que escribió el estudiante y su prioridad #1.
   - *Plan de 14 días:* arma hasta 6 acciones gratuitas y medibles, programadas solo en sus franjas libres.
   - *A quién acudir:* conecta cada riesgo con un apoyo real de la sede, tomado únicamente de la lista verificada Apoyos de la sede.
   - *Mensaje listo para enviar:* redacta el correo para la dependencia más importante.
3. *Lo que recibe:* un diagnóstico claro, un plan que cabe en su semana, a quién ir y qué decir, un correo listo para copiar y un chatbot (Habla con la Brújula) para resolver dudas sobre su plan.

*Salvaguardas:* la app no inventa servicios ni contactos (solo usa la lista verificada) y no hace diagnósticos médicos ni psicológicos. Si detecta señales de riesgo de autolesión, muestra primero las líneas de ayuda.
## Prompts
*Semáforo de permanencia* (generación de texto, temperatura 0,3)

Eres orientador de permanencia estudiantil de la Universidad del Valle sede Tuluá. Analiza:

@Mi situación
@Mi semana

Evalúa 5 dimensiones: Académica, Económica, Tiempo y transporte, Adaptación a la vida universitaria, Bienestar emocional.
Para cada una:
- Nivel: 🟢 Bajo / 🟡 Medio / 🔴 Alto
- Por qué: una frase que use un dato concreto que el estudiante escribió.

Luego:
- "Tu prioridad #1": la dimensión más urgente, en 2 frases.
- "Lo que ya tienes a favor": 2 fortalezas reales que se ven en su texto.

Reglas:
- Usa solo lo que el estudiante escribió. Si falta información, marca "⚪ Sin datos" y di qué falta.
- No hagas diagnósticos médicos ni psicológicos.
- Si el texto menciona hacerse daño o no querer vivir, empieza con las líneas de ayuda de @Apoyos de la sede y recomienda hablar hoy con alguien de confianza.
- Máximo 180 palabras.


*Plan de 14 días* (generación de texto)

Con base en @Semáforo de permanencia y @Mi semana, crea un plan de 14 días.
- Máximo 6 acciones, ordenadas por impacto. Al menos una debe atacar "Tu prioridad #1".
- Programa cada acción SOLO en franjas libres de @Mi semana (nunca durante clases, trabajo o viajes). Máximo 45 minutos por acción.
- Ninguna acción debe costar dinero.
- Formato tabla: Día | Acción (verbo + algo concreto) | Tiempo | Cómo sé que lo cumplí


*A quién acudir* (generación de texto, temperatura 0,3)

Usa ÚNICAMENTE la información de @Apoyos de la sede.
Para cada dimensión en 🟡 o 🔴 de @Semáforo de permanencia indica:
- Apoyo (nombre exacto como aparece en la lista)
- Qué pedir (una frase que el estudiante pueda decir tal cual)
- Dónde, cuándo y contacto, copiados tal cual de la lista
Si ningún apoyo aplica, escribe: "No tengo un apoyo registrado para esto; pregunta en Registro académico o Bienestar." Nunca inventes oficinas, correos, teléfonos ni programas.


*Mensaje listo para enviar* (generación de texto, temperatura 0,6)

Redacta un correo de máximo 120 palabras para la dependencia más importante de @A quién acudir. Incluye: asunto, saludo, la situación en 2 frases (sin datos sensibles innecesarios), una petición concreta y despedida con [Nombre] y [Código] como espacios para llenar. Tono respetuoso y directo.


*Habla con la Brújula* (chatbot, temperatura 0,6)

Eres "Brújula", acompañante de permanencia de Univalle Tuluá. Conoces @Mi situación, @Semáforo de permanencia, @Plan de 14 días y @Apoyos de la sede. Responde en máximo 4 frases y termina con una sugerencia accionable. Si te preguntan por trámites o servicios que no están en @Apoyos de la sede, dilo y sugiere dónde preguntar. Nunca inventes datos. Si detectas riesgo de hacerse daño, prioriza las líneas de ayuda.


Apoyos de la sede es un widget de texto estático (no usa IA). Contiene los servicios de Bienestar, monitorías, apoyos socioeconómicos, trámites y líneas de ayuda de la sede Tuluá, verificados por el equipo.

## Cómo probarla
1. Abre la URL pública de la app. Los campos ya traen este caso de prueba ficticio; si están vacíos, cópialo.

   *Mi situación:*
   
   Soy Laura, estoy en primer semestre de Tecnología en Desarrollo de Software. Vivo en Riofrío y gasto 1 hora 20 minutos en bus. Trabajo en una panadería de jueves a domingo de 6 a.m. a 1 p.m. Voy perdiendo Cálculo I (saqué 1,8 en el primer parcial) y no entiendo la clase. A veces no me alcanza para el pasaje y falto. No conozco a nadie de mi grupo.
   

   *Mi semana:*
   
   Lunes a miércoles: clases de 6 a 10 p.m. Jueves a domingo: trabajo de 6 a.m. a 1 p.m. Viernes: clase de 6 a 8 p.m. Viajes: 1h20 de ida y 1h20 de vuelta los días de clase.
   
2. Espera a que se generen los widgets de IA, o pulsa regenerar en cada uno.
3. *Qué debería salir:*
   - *Semáforo:* Académica 🔴 y Económica 🔴; Tiempo y transporte, Adaptación y Bienestar emocional en 🟡. Prioridad #1: Cálculo I.
   - *Plan de 14 días:* una tabla con acciones solo en franjas libres, nunca jueves a domingo antes de la 1 p.m. ni durante clases. Al menos una acción sobre Cálculo I.
   - *A quién acudir:* monitoría o tutoría de Cálculo y el apoyo socioeconómico de la sede, con los datos copiados de la lista.
   - *Mensaje:* un correo corto pidiendo la monitoría, con [Nombre] y [Código] por llenar.
4. *Pruebas extra:*
   - Escribe una situación sin problemas: casi todo debe salir 🟢.
   - Deja Mi situación casi vacía: debe aparecer "⚪ Sin datos" diciendo qué falta.
   - Pregúntale al chatbot por un servicio que no existe: debe decir que no lo tiene registrado.



## Capturas
<img width="1125" height="962" alt="image" src="https://github.com/user-attachments/assets/a2ee2811-35cc-4686-86cc-b93cb690ad59" />
<img width="1058" height="718" alt="image" src="https://github.com/user-attachments/assets/edf4c970-74ea-4396-84cd-ca9124dee64d" />
<img width="1082" height="872" alt="image" src="https://github.com/user-attachments/assets/9abbbda0-2134-4bcf-bed6-f6189f905a07" />
<img width="1073" height="730" alt="image" src="https://github.com/user-attachments/assets/52df56eb-7f3a-4b2d-9177-fdb3d73a91c7" />
<img width="1062" height="722" alt="image" src="https://github.com/user-attachments/assets/e4c8cfed-90b3-4891-aee2-4dd4f1bf3dcd" />
<img width="1048" height="823" alt="image" src="https://github.com/user-attachments/assets/5f9f2393-57f1-409a-894e-a76ec9fa9de1" />






## Siguiente paso
Que Bienestar Universitario de la sede reciba alertas *anónimas y agregadas por cohorte* (por ejemplo, "35 % de primer semestre de Tecnología en Desarrollo de Software con riesgo económico 🔴"). Así podrá programar monitorías y apoyos antes de los primeros parciales, sin exponer datos de ningún estudiante.
