---
# try also 'default' to start simple
theme: ./slidev-theme-hu
# https://sli.dev/custom/highlighters.html
highlighter: shiki
# show line numbers in code blocks
lineNumbers: false
# some information about the slides, markdown enabled
info: |
  ## Slidev Template for HU.

  Learn more at [Sli.dev](https://sli.dev)
fonts:
  sans: 'Avenir'
  serif: 'Roboto Slab'
  mono: 'Cascadia Mono'
# persist drawings in exports and build
drawings:
  persist: false
# page transition
transition: fade-out
# use UnoCSS
css: unocss
themeConfig:
  paginationX: r
  paginationY: t
  paginationPagesDisabled: [1]
layout: cover
---

<link rel="stylesheet" type="text/css" href="v1ar.css" />

# Ori&euml;ntatie op Artificial Intelligence

### Ori&euml;ntatie op Ori&euml;ntatie op AI

---
layout: chaptertitle
---

# Wat is AI?

---
layout: image-right
image: ai.jpg
---

# Artificial Intelligence

 &nbsp;
## Voorbeelden
 &nbsp;
## Doel
 &nbsp;
## Methodes
 &nbsp;
## Fundamenten

---
layout: image-right
image: pepper.jpg
---

# Voorbeelden

- Game bots
- Computer Vision
- Image generation
- LLMs / Chatbots
- Patroon-herkenning
- Problem solving
- Robotica
- Self-driving cars

---
layout: image-right
image: vision.png
---

# Doelen

- (Complexe) problemen oplossen
  - Plannen
  - Zoeken
- Omgaan met "mens-problemen"
  - Zintuigelijke informatie
  - Taal
- Taken versnellen
- Kosten besparen

- *General AI?*

---
layout: image-left
image: ai_types.png
---

# Methodes

- Symbolische AI
  - Good Old Fashioned AI *(S2 AI)*
- Subsymbolische AI
  - Data Science *(S3 AI)*
  - (Deep) Machine Learning *(S4 AI)*
- Synergie

---
layout: image-right
image: foundations.jpg
---

# Fundamenten

- Programmeren
- Data
- Wiskunde
- Cognitieve wetenschap
- Filosofie

---
layout: chaptertitle
---

# Agents

---
layout: image-right
image: gofai.jpg
---

# Good Old Fashioned AI

- Gedachten en gedrag nabootsen met computer
  - Wat is intelligentie?
  - Hoe redeneren mensen?
  - Hoe wordt gedrag bepaald?

- Kennis wordt in het systeem gestopt
  - Waarnemingen
  - Feiten
  - Verbanden

---
layout: image-right
image: mario.svg
---

# Agents

- Modelleren van autonome intelligente systemen
  - Single task intelligentie
  - Communicatie en samenwerking om doel te bereiken
- Reinforcement learning
  - Agent wordt in een omgeving geplaatst
  - Agent onderneemt acties
  - Feedback uit omgeving
  - Agent wil reward maximaliseren

&nbsp;

*Dit is een voorbeeld van leren zonder data!*


---
layout: image-left
image: prisoner.jpg
---

# Speltheorie

- Agents kunnen ook antagonistisch zijn
- Elke agent wil eigen reward maximaliseren
- Speltheorie: bestuderen en modelleren interacties
  - Agents zijn rationeel
  - Er is geen communicatie*

<v-click>

### **Bijvoorbeeld**

- Twee verdachten, elk onafhankelijk ondervraagd
- Als A bekent en de B ontkent (verraad): lange straf voor A, maar B vrijuit
- Als beide bekennen: medium straf voor beide
- Als beide ontkennen: korte straf voor beide
</v-click>

<v-click>

*Wat is de beste strategie?*

</v-click>

<v-click>

*Wat als we dit experiment met dezelfde personen meerdere keren herhalen?*

</v-click>


---
layout: chaptertitle
---

# Data en Machine-learning

---
layout: image-right
image: neurons.jpg
---

# New Fangled AI

- Computer bootst niet eerst gedachten na, maar direct gedrag
- Data-gedreven
  - Statistiek en kansen
- Neurale netwerken $\leftarrow$ hersenen
- Data opgeslagen als (veel) getallen
  - Dichter bij de taal van de computer dan die van ons
  - Lineaire algebra (matrices en vectoren)
  - Calculus (afgeleides)

---
layout: image-right
image: data-bc.jpg
---

# Wat is data?

- (Bijna) zo oud als de mensheid

$$\text{mens} = \text{dier} + \text{vuur} + \text{data}$$

- Symbolische (numerieke) weergave van aspecten van de werkelijkheid
- Kennis vastgelegd en overdraagbaar zonder direct contact

- **Alles is data**
    - Tekst
    - Beeldmateriaal
    - Geluid (incl. gesproken taal)
    - Inventarissen, tegoeden
    - Statistieken
    - ...

---
layout: image-left
image: data.jpg
---

# Data in de computer

- Voor de computer is alles getallen 
    - bits en bytes
    - (sub)pixels in een plaatje
    - amplitude van een (geluids)golf
- Veel getallen samen
    - vectoren en matrices
- Machine-learning modellen zijn berekeningen op getallen/vectoren
- Kies de vorm van de berekening, en zoek (leer) de beste getallen
- Abstract probleem, geeft een algemene oplossing

---

# Machine Learning

*Als we data beschouwen als getallen in de computer kunnen we op zoek naar wiskundige functies die op basis van de waardes in de data bepaalde waardes teruggeeft, en die waardes gebruiken als voorspelling.*

&nbsp;

## Uitdagingen

 - Data in de juiste vorm krijgen
 - Data opschonen
 - De juiste soort functie kiezen
      - Niet te simpel, niet te complex
 - De functie fine-tunen met de juiste parameters
     - Niet handmatig, maar met **machine learning**

---
layout: image-right
image: regression.png
---

# Lineaire regressie (project)
- Vind een lijn door punten in een grafiek (lineaire functie, $y = ax + b$).
- Input en (gewenste) output zijn getallen, data-voorbeelden beschikbaar.
- Begin met een gok, en schuif daarna de lijn steeds een beetje de juiste kant op.
- Optimalisatie: zoek de waardes van $a$ en $b$ zodat de voorspelde $y$ zo dicht mogelijk bij de juiste waardes liggen, voor alle beschikbare data-voorbeelden.



---

# Neurale Netwerken

<img src="./nn.jpg" style="width:50%; margin: auto" />

---
layout: chaptertitle
---

# Artificial Intelligence
## De afstudeerrichting

---

# Wat ga je leren?

- Technieken achter AI begrijpen
  - Wat is data, en hoe kunnen we dat in de computer stoppen
  - Welke bewerkingen helpen ons het probleem te begrijpen en op te lossen?
- (Data)problemen **analyseren**
  - oplossingen **ontwerpen** en **programmeren**
  - **adviseren** over de implementatie van deze oplossingen


&nbsp;

&nbsp;

## Wat niet?

- Gebruik van AI tools
  - is geen AI skill, en is ongeacht de richting die je kiest iets waar je mee te maken kan krijgen

---

# Waarom?

- *AI is de "silver bullet" die elk probleem voor ons op gaat lossen.*

&nbsp;

<v-click>

<img src="./orly.jpg" style="width:50%; margin: auto" />

</v-click>

&nbsp;

<v-click>

- **Nee, en juist daarom is het belangrijk de serieuze oplossingen van bullshit te onderscheiden.**

</v-click>

---
layout: image-right
image: chatgpt.jpg
---

# Maar AI kan alles al...

- Artificial Intelligence is nooit af
- Altijd behoefte aan HBO-ers om nieuwste technieken toe te passen

&nbsp;

*Juist nu generatieve AI zo'n grote impact op de samenleving heeft, is het begrijpen ervan essentieel.*

---
layout: chaptertitle
---

# Ok, stel, ik kies AI
## Hoe ziet dat eruit?

---
layout: image-right
image: s2.jpg
---

# Semester 2: Fundamentals of Artificial Intelligence

- Programmeren (Python en C++)
- Logica
- Algoritmiek en datastructuren
- Computer-architectuur
- Coding Skills
- Project: Game
  - Eigen invulling
  - AI opponenten
  - Toepassing algoritmes / datastructuren


---
layout: image-left
image: s3.png
---

# Semester 3: Data Science

- Voorspellende modellen
- Werken met data
- Achterliggende wiskunde
- Tooling: Numpy, Seaborn, 
- (Data)-problemen begrijpen en oplossen
- Ethische afwegingen
- Project: Data Science dashboard
  - Werken met een externe opdrachtgever
  - Business understanding
  - Implementeren en trainen van modellen
  - Evalueren en visualiseren resultaten

---
layout: image-right
image: s4.jpg
---

# Semester 4: Deep Learning

- Neurale netwerken
- Beeldverwerking
- Taalmodellen
- Reinforcement learning
- Simulatie
- Wiskunde voor multi-dimensionale berekeningen
- Project: Deep Learning pipeline
  - Externe opdrachtgever
  - Beeld of taal (afhankelijk van gekozen project)
  - Data-understanding
  - Toepassing technieken op echte data

---
layout: image-left
image: daarna.jpg
---

# Na Semester 4

- Stage / afstuderen binnen AI domein
    - Data Science
    - Machine-learning problemen
    - Computer Vision
    - Taal-modellen tunen

&nbsp;

## Daarna

- Aan het werk als data-scientist, machine learning engineer, of simulation-expert
- Doorstuderen met een HBO of universitaire master

---
layout: chaptertitle
---

# Maar nu eerst...

---
layout: image-right
image: s1.jpg
---

# Orientatie op AI

- **Na de pauze**: kennismaken met AI
  - Neurale netwerken
  - Beeld 
  - Taal
- Algoritmiek **(4 punten)**
  - Zoeken
  - Sorteren
  - Recursie
- Data Science **(4 punten)**
  - Statistiek
  - Lineaire regressie
  - Data-analyse en visualisatie (in project)
- Simulatie **(2 punten)**
  - Agents
  - Speltheorie

---
layout: chaptertitle
---

# Vragen?
