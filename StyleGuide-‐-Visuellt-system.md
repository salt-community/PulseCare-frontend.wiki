# Visuellt system

Det visuella systemet beskriver de **grundläggande visuella byggstenar** som används i *PulseCare*. Syftet är att skapa ett **sammanhållet, konsekvent och förutsägbart** uttryck genom hela applikationen, oavsett vy, roll eller enhet.

Det visuella systemet fungerar som ett gemensamt ramverk för design och implementation och ska användas av både designers och utvecklare.

---

## Syfte med det visuella systemet

Det visuella systemet ska:

- Skapa ett igenkännbart och professionellt uttryck  
- Stödja tydlig informationshierarki och läsbarhet  
- Minska kognitiv belastning för användaren  
- Säkerställa konsekvens mellan olika vyer och roller  
- Underlätta skalbar utveckling av nya funktioner  

Alla visuella beslut ska kunna härledas till detta system.

---

## Översikt över delar i det visuella systemet

Det visuella systemet omfattar följande huvudområden:

- Färg  
- Typografi  
- Spacing och layout  
- Ikonografi  
- Elevation och ytor  

Varje område dokumenteras separat nedan.

---

## Färg

### Syfte

Färgsystemet används för att:
- Förmedla hierarki och fokus  
- Kommunicera status och feedback  
- Skapa ett lugnt och tillitsfullt visuellt uttryck  

### Struktur (att fyllas i)

- **Primära färger** /* Calm pastel blue - primary brand */

    --primary: #5FAED6;

    --primary-foreground: #FFFFFF;

    --primary-light: #CDE9F5;

    --primary-dark: #3B7FA3;

- **Sekundära färger** /* Soft sage green - health/success */

    --secondary: #8FBFA8;

    --secondary-foreground: #1F3D2E;

- **Neutrala färger**
  -  
- **Semantiska färger** (success, warning, error, info)  /* Warm coral - alerts/reminders */

    --accent: #F2A08F;
    --accent-foreground: #663026;

    --muted: #EEF3F6;
    --muted-foreground: #5F6F7A;

    --destructive: #D9534F;
    --destructive-foreground: #FFFFFF;

    --border: #DCE6EE;
    --input: #DCE6EE;
    --ring: #5FAED6;

- **Gradients** 

    --gradient-primary: linear-gradient(
    135deg,
    #CDE9F5 0%,
    #5FAED6 100%
  );

  --gradient-hero: linear-gradient(
    180deg,
    #F7FAFC 0%,
    #EFF6FA 100%
  );

  --gradient-card: linear-gradient(
    145deg,
    #FFFFFF 0%,
    #F7FAFC 100%
  );

- **Shadows**

    --shadow-sm: 0 1px 2px 0 rgba(29, 42, 51, 0.04);

    --shadow-md: 0 4px 12px -2px rgba(29, 42, 51, 0.08);

    --shadow-lg: 0 12px 32px -4px rgba(29, 42, 51, 0.12);

    --shadow-glow: 0 0 24px rgba(95, 174, 214, 0.25);

### Riktlinjer

-  
-  

---

## Typografi

### Syfte

Typografin ska:
- Säkerställa hög läsbarhet  
- Skapa tydlig visuell hierarki  
- Vara konsekvent mellan roller och vyer  

### Struktur (att fyllas i)

- **Primär font**
  -  
- **Fallback-font**
  -  
- **Typografisk skala**
  -  

### Riktlinjer

-  
-  

---

## Spacing och layout

### Syfte

Spacing och layout styr hur information grupperas och upplevs.

Målet är att:
- Skapa tydliga visuella relationer  
- Undvika överbelastade vyer  
- Ge struktur utan att skapa onödiga tomrum  

### Struktur (att fyllas i)

- **Spacing-enhet**
  -  
- **Grid-system**
  -  
- **Maxbredd för innehåll**
  -  

### Riktlinjer

-  
-  

---

## Ikonografi

### Syfte

Ikoner används för att:
- Stödja text, inte ersätta den  
- Förstärka igenkänning och navigering  

### Struktur (att fyllas i)

- **Ikonbibliotek**
  -  
- **Storlekar**
  -  

### Riktlinjer

-  
-  

---

## Elevation och ytor

### Syfte

Elevation används för att:
- Skapa visuell hierarki mellan ytor  
- Förtydliga interaktiva element  

### Struktur (att fyllas i)

- **Bakgrundsnivåer**
  -  
- **Kort / paneler**
  -  

### Riktlinjer

-  
-  

---

## Konsistens mellan roller

Det visuella systemet ska tillämpas konsekvent för både vårdpersonal och patienter.

Skillnader mellan roller ska:
- Uppstå genom informationsmängd och prioritering  
- Inte genom helt olika färger, typsnitt eller komponenter  

Det visuella systemet är gemensamt för hela *PulseCare*.

---

## Förvaltning och vidareutveckling

- Ändringar i det visuella systemet ska dokumenteras  
- Större förändringar ska kommuniceras till hela teamet  
- Design tokens ska uppdateras i både dokumentation och kod  

Det visuella systemet ska utvecklas **kontrollerat och konsekvent**.

---

## Sammanfattning

Det visuella systemet är grunden för *PulseCare*s visuella identitet.  
Genom att följa detta system säkerställs ett enhetligt, professionellt och användarcentrerat gränssnitt som håller över tid.

Nästa steg i wikin är **UI-komponenter**, där systemets byggstenar konkretiseras.
