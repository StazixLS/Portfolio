---
start_date: "2026-04"
end_date: "2026-04"
project_type: "course"
title_fr: "Eyes on the Road"
title_en: "Eyes on the Road"
tags: ["Unity","C#","Supabase","API"]
link: ""
full_cover: true
image: "/assets/projects/Eyes-on-the-Road/Chargement.png"
favicon: "/assets/projects/Eyes-on-the-Road/Icon.png"
video: ""
video_embed: ""
gallery:
  - "/assets/projects/Eyes-on-the-Road/Radar.mp4"
  - "/assets/projects/Eyes-on-the-Road/Interception.mp4"
  - "/assets/projects/Eyes-on-the-Road/Contravention.mp4"
  - "/assets/projects/Eyes-on-the-Road/Chargement.png"
captions_fr: ["Radar","Interception","Contravention","Écran de chargement"]
captions_en: ["Radar","Traffic stop","Ticket","Loading screen"]
subtitle_fr: "Pokédex · Contrôles routiers et météo en temps réel"
summary_fr: "Un contrôle routier sur Unity, avec les données des voitures sur Supabase et la météo réelle de Montpellier."
role_fr: "Gameplay et intégration des API"
subtitle_en: "Pokédex · Traffic stops and live weather"
summary_en: "A Unity traffic stop game using vehicle records from Supabase and live weather from Montpellier."
role_en: "Gameplay and API integration"
description_fr: |
  J’ai commencé ce projet le 16 avril 2026 sur Unity. Pour le Pokédex, j’ai choisi des voitures. On joue un policier qui contrôle la vitesse des véhicules au radar ([aperçu](#gallery-1)). Quand quelqu’un roule trop vite, on l’arrête pour lui mettre une amende ([aperçu](#gallery-2)).

  ## Gameplay

  Il faut remplir le procès-verbal avec les informations du radar, du permis et de la carte grise. Sur la vidéo, par exemple, la voiture roule à 153 km/h au lieu de 130 ([aperçu](#gallery-3)). Si on se trompe en remplissant les champs, on gagne moins d’argent, voire on en perd.

  ## Mon rôle

  J’ai récupéré les données des voitures depuis une base Supabase. Pour les panneaux en bord de route, j’ai fait un placement aléatoire pour habiller la map. J’ai aussi repris le système de halo du projet La Poste. J’ai dû en corriger une partie qui ne fonctionnait plus sur ce projet.

  ## Ce dont je suis le plus fier

  La météo. Je voulais qu’en lançant le jeu à Montpellier on retrouve le temps qu’il faisait dehors. Je récupère les données météo de la ville avec une requête API, puis mon `WeatherManager` règle les nuages, la pluie ou la neige dans Tenkoku. Le jeu suit aussi le cycle jour-nuit.

  ## Ce que j’en ai retenu

  C’était la première fois que je faisais des requêtes API. C’est ce qui m’a donné le plus de mal au début. Je ne pensais pas pouvoir m’en servir pour autant de choses dans un même jeu, des fiches des voitures jusqu’à la météo.
description_en: |
  I started this Unity project on April 16, 2026. For the Pokédex assignment, I chose cars. You play a police officer checking vehicle speeds with a radar gun ([preview](#gallery-1)). When someone breaks the speed limit, you pull them over ([preview](#gallery-2)).

  ## Gameplay

  You fill out the ticket using the radar reading, the driver’s licence and the registration papers. In the clip, the car was doing 153 km/h in a 130 zone ([preview](#gallery-3)). Mistakes on the form reduce your earnings and can even cost you money.

  ## My role

  I fetched vehicle records from a Supabase database. I added random placement for roadside signs to dress up the map. I also reused the highlight system from La Poste and fixed parts of it that no longer worked in this project.

  ## What I’m proudest of

  The weather. I wanted to launch the game in Montpellier and see the same conditions as outside my window. I fetch the city’s weather through an API and my `WeatherManager` adjusts clouds, rain and snow in Tenkoku. The game also follows the day and night cycle.

  ## What I took away from it

  This was my first time making API requests and the hardest part to get my head around at first. I hadn’t realised how many uses they could have in one game, from vehicle records to the weather.
---
