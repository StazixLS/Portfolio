---
start_date: "2025-11-07"
end_date: "2025-11-12"
project_type: "course"
title_fr: "Puzzle en miroir"
title_en: "Mirror Puzzle"
tags: ["Unity","C#","AnimationCurve"]
link: ""
full_cover: true
image: "/assets/projects/Puzzle-en-miroir/Cover.webp"
favicon: "/assets/projects/Puzzle-en-miroir/Icon.svg"
video: ""
video_embed: ""
gallery:
  - "/assets/projects/Puzzle-en-miroir/Relais.mp4"
  - "/assets/projects/Puzzle-en-miroir/Miroir.mp4"
  - "/assets/projects/Puzzle-en-miroir/Levier.mp4"
captions_fr: ["Changement de personnage","La balle","Le levier"]
captions_en: ["Switching characters","The ball","The lever"]
team_size: 2
subtitle_fr: "Deux personnages, un seul joueur"
summary_fr: "Un puzzle solo où on contrôle deux personnages à tour de rôle pour ouvrir les portes de chaque côté d’une vitre."
role_fr: "Interactions et animations"
subtitle_en: "Two characters, one player"
summary_en: "A solo puzzle where you switch characters to open doors on either side of a glass wall."
role_en: "Interactions and animation"
description_fr: |
  Un projet de cours sur les courbes d’animation, fait à deux sur Unity sur trois ou quatre jours de travail. On est partis des maps Minecraft où une vitre sépare les deux joueurs et où chacun doit aider l’autre à avancer. Ici on joue seul et on alterne entre les deux personnages avec Alt gauche.

  ## La consigne

  Utiliser des `AnimationCurve`. On en a mis sur les déplacements des personnages, la caméra, les portes, la balle, les boutons au sol et le levier.

  ## Gameplay

  Dans la première salle, on laisse le personnage rouge sur le bouton et on passe au bleu pour franchir la porte ([aperçu](#gallery-1)). De l’autre côté, on peut poser la balle sur un deuxième bouton pour que le rouge puisse continuer ([aperçu](#gallery-2)).

  ## Côté code

  Sur le bouton, la valeur de la courbe sert à calculer de combien il s’enfonce. Sur le levier, elle sert à calculer son angle de rotation ([aperçu](#gallery-3)). Je pouvais donc changer la façon dont le levier bascule directement dans l’inspecteur. C’est le rendu des boutons, du levier et des portes que je préfère sur ce projet.

  ## Ce que j’en ai retenu

  On a eu très peu de temps. La rotation de la caméra en particulier n’est pas très agréable à prendre en main. Par contre, sur les petits mécanismes, je trouve qu’avec une courbe et quelques réglages on arrive assez vite à donner du poids au mouvement.
description_en: |
  A Unity assignment on animation curves, built by two of us in three or four days. We borrowed the idea from Minecraft maps where a glass wall separates two players and each has to help the other progress. Here you play solo and press Left Alt to switch characters.

  ## The brief

  We had to use Unity’s `AnimationCurve`. We used curves for character movement, the camera, doors, the ball, pressure plates and the lever.

  ## Gameplay

  In the first room, you leave Red on the plate and switch to Blue to get through the door ([preview](#gallery-1)). On the other side, you can put a ball on a second plate so Red can move on ([preview](#gallery-2)).

  ## Under the hood

  On the plate, the curve determines how far the button sinks. On the lever, it determines the angle of rotation ([preview](#gallery-3)). I could tweak the feel of the lever directly in the Inspector. The plates, lever and doors are my favourite parts of this project.

  ## What I took away from it

  We had very little time. The camera rotation in particular still feels awkward. For the smaller mechanisms, though, a few adjustments to a curve went a long way towards giving the movement some weight.
---
