# Programación Funcional y  Reactiva Segundo Bimestre 
## Evaluación Parcial 

Los datos utilizar provienen de los torneos de tenis ATP disponibles aquí, aunque los 
datos con los que trabajará han sido, ligeramente, modificados. 
La estructura de los datos es la siguiente: 

- tourney_id: Identificador del torneo 
- tourney_name: Nombre del torneo 
- surface: Tipo de superficie 
- draw_size: Etapa del torneo 
- tourney_level: Nivel del torneo 
- tourney_date: Fecha en la que se realizó el torneo 
- match_num: Identificador del encuentro. 
- players_info: JSON con información de los jugadores del torneo (se seleccionó 
partidos con 2 jugadores). Por cada jugador se tienen los siguientes datos: 
- Id (id): Identificador del jugador 
- Name (name): Nombre del jugador 
- Hand (hand): En qué mano lleva regularmente la raqueta 
- Height (height): Altura del jugador 
- IOC (ioc): Identificador de la nacionalidad del jugador 
- Age (age): Edad del jugador. 
- Rank (rank): Posición en el ranking del jugador 
- Rank points (rank_points): Puntos del jugador 
- match_info: JSON con información del encuentro. Por cada partido se tiene la 
siguiente información: 
- Score (score): Puntaje del encuentro 
- Best of (best_of): Número de sets a jugar 
- Minutes (minutes): El número de minutos que duró el partido 
- Winner Id. (winner_id): Identificador del ganador 
- Losser Id. (losser_id): Identificador del perdedor 

El archivo .csv ha sido cargado al entorno virtual de aprendizaje a través de un 
anuncio. 

### Las actividades a desarrollar son las siguientes: 
- Responder a las preguntas:  
**¿Cuántos torneos se jugaron en el 2022?**
  //Cantidad de Torneos 2022
  val cantidadTorneos = data.flatMap(elem => elem.get("tourney_id")).filter(_.nonEmpty)
    .distinct
    .size 
   --Cantidad de Torneos--
     145
- ¿Cuáles los nombres de los torneos que se jugaron el 2022? 
- Realice un Análisis Exploratorio de Datos de los datos hand y height, así como 
también para los datos best_of y minutes. Acompañe sus análisis con gráficos.  
- Además, debe formular una pregunta de complejidad media que se pueda 
responder con los datos que usted cuenta. Se considera a una pregunta de 
complejidad media, a aquella pregunta en donde intervienen varias columnas y se 
incluye alguna propiedad de los objetos JSON que se encuentran disponibles. Por 
ejemplo: ¿Cuáles son los nombres, altura, mano preferida y los nombres de los 
torneos que disputó el jugador con mayor edad? Ponga su inventiva a trabajar y 
trate de formular preguntas cuyas respuestas pueden ser interesantes. 
La calificación de la actividad se hará presentando a su tutor su código.