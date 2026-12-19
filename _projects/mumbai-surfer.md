---
start_date: "2026-03"
end_date: "2026-03"
project_type: "course"
title_fr: "Mumbai Surfer"
title_en: "Mumbai Surfer"
tags: ["Unreal Engine 5","C++","Android"]
link: ""
full_cover: true
image: "/assets/projects/Mumbai-Surfer/Cover.webp"
favicon: "/assets/projects/Mumbai-Surfer/Icon.png"
video: ""
video_embed: ""
portrait_gallery: true
gallery:
  - "/assets/projects/Mumbai-Surfer/Course.mp4"
  - "/assets/projects/Mumbai-Surfer/Bonus.mp4"
captions_fr: ["Course","Bonus"]
captions_en: ["Run","Power-ups"]
subtitle_fr: "Runner mobile · Moins d’une semaine en équipe"
summary_fr: "Un runner sur Android pour lequel j’ai programmé les bonus et malus qui se cumulent pendant la course."
role_fr: "Gameplay et aide sur l’interface"
subtitle_en: "Mobile runner · Team project in under a week"
summary_en: "An Android runner where I programmed stackable power-ups and penalties."
role_en: "Gameplay and UI support"
description_fr: |
  Un runner sur Android fait en groupe en moins d’une semaine, pour un cours en dehors de ma spécialité. On court sur trois voies, on saute sur les trains et on évite les obstacles ([aperçu](#gallery-1)).

  ## Mon rôle

  Je me suis occupé des éléments de gameplay (GPE), surtout des bonus et des malus. J’ai aussi donné un coup de main à un camarade sur l’interface.

  L’aimant attire les pièces, la canette de Monster double le score et les Crocs permettent de sauter plus haut. Quand on les ramasse, on les voit directement aux pieds du personnage ([aperçu](#gallery-2)). Il y a aussi un malus qui fait perdre des points tant qu’on court.

  ## Côté code

  Les effets peuvent se cumuler. J’ai utilisé un `enum` de flags (`EBoostType`), avec un bit par effet. Je peux donc vérifier si l’aimant est actif et le retirer à la fin de sa durée sans toucher aux autres bonus.

  Un exemple que j’aime bien, c’est le calcul du score. Le malus multiplie les points gagnés par -1 et la Monster par 2. Si on ramasse les deux en même temps, on perd des points deux fois plus vite.

  ## Ce que j’en ai retenu

  C’est la partie bonus et malus dont je suis le plus fier. Ce projet m’a confirmé que les GPE, c’est ce que je préfère faire. L’UI me plaît un peu moins, même si je sais toujours en faire.
description_en: |
  An Android runner we built as a group in under a week for a class outside my specialisation. You switch between three tracks, jump onto trains and dodge obstacles ([gameplay](#gallery-1)).

  ## My role

  I worked on the gameplay elements, mainly the power-ups and penalties. I also helped a teammate with some of the UI.

  The magnet attracts coins, a can of Monster doubles your score and Crocs let you jump higher. Pick them up and they appear on the character’s feet ([preview](#gallery-2)). One of the penalties makes you lose points as you run.

  ## Under the hood

  Effects can stack. I used an enum of flags (`EBoostType`), with one bit per effect. I can check whether the magnet is active and remove it when its timer runs out without affecting any other power-ups.

  My favourite example is the score calculation. The penalty multiplies incoming points by -1 and the Monster can multiplies them by 2. Pick up both and you lose points twice as fast.

  ## What I took away from it

  The pickups are the part I’m proudest of. This project confirmed how much I enjoy programming gameplay elements. I’m still happy to help out with UI, though I enjoy it a bit less.
---
