# Användarroller och användningskontext

Detta avsnitt beskriver de **användarroller** som finns i *PulseCare* samt den **användningskontext, behov och designpåverkan** som följer av respektive roll. Syftet är att säkerställa att användargränssnittet utformas med rätt informationsnivå, interaktionsmönster och visuellt uttryck för varje användargrupp.

Skillnader mellan roller är ett **medvetet och styrande designbeslut** och ska vara konsekventa genom hela applikationen.

---

## Översikt över användarroller

*PulseCare* har två primära användarroller:

- **Vårdpersonal**
- **Patient**

Båda rollerna använder samma underliggande system, men exponeras för **olika vyer, funktioner och informationsmängder** baserat på ansvar, kompetens och användningsfrekvens.

---

## Roll: Vårdpersonal

### Användningskontext

Vårdpersonal använder *PulseCare* som ett **professionellt arbetsverktyg** i sitt dagliga arbete. Systemet används ofta parallellt med andra system och under tidspress.

Användningen präglas av:
- Hög användningsfrekvens  
- Behov av snabb överblick  
- Krav på effektiv navigering  
- Tydlig och konsekvent informationsstruktur  

### Primära mål

- Få snabb tillgång till patientöversikter  
- Kunna navigera mellan patienter och vyer utan onödiga moment  
- Tolka data korrekt och effektivt  
- Utföra åtgärder med minsta möjliga antal steg  

### Designimplikationer

Gränssnitt för vårdpersonal ska:
- Tillåta **högre informationsdensitet**  
- Prioritera tabeller, listor och sammanfattande vyer  
- Använda tydlig visuell hierarki snarare än stora luftiga ytor  
- Minimera visuella distraktioner och onödiga animationer  
- Vara konsekvent i struktur mellan olika vyer  

Designen ska signalera **professionalitet, stabilitet och förutsägbarhet**.

---

## Roll: Patient

### Användningskontext

Patienter använder *PulseCare* mer **sporadiskt** och med varierande grad av digital vana. Informationen som presenteras kan vara känslig eller komplex.

Användningen präglas av:
- Lägre användningsfrekvens  
- Varierande teknisk förförståelse  
- Behov av trygghet och begriplighet  
- Fokus på personlig information  

### Primära mål

- Förstå sin egen hälsosituation  
- Få tydlig återkoppling på vad som visas och vad som förväntas  
- Känna kontroll och trygghet i interaktionen  
- Kunna använda systemet utan utbildning eller instruktion  

### Designimplikationer

Gränssnitt för patienter ska:
- Ha **lägre informationsdensitet**  
- Presentera information stegvis och prioriterat  
- Använda tydligt språk och undvika onödigt fackspråk  
- Ha generösa marginaler och tydliga primära handlingar  
- Ge kontinuerlig och begriplig feedback  

Designen ska i första hand signalera **trygghet, enkelhet och tillgänglighet**.

---

## Gemensamma principer mellan roller

Trots skillnader i användningsmönster ska följande vara gemensamt i *PulseCare*:

- Samma färgsystem och design tokens  
- Samma typografiska hierarki  
- Samma interaktionsmönster för likvärdiga handlingar  
- Återanvändning av UI-komponenter där det är möjligt  

Skillnader ska uppstå genom **komposition, prioritering och informationsurval**, inte genom helt separata designsystem.

---

## Medvetna skillnader i gränssnitt

Skillnader mellan roller ska vara:
- Dokumenterade  
- Konsekventa  
- Motiverade utifrån användningskontext  

Det är inte tillåtet att:
- Återanvända vårdpersonalens vyer direkt för patienter  
- Introducera rollspecifika komponenter utan dokumentation  
- Öka informationsdensiteten i patientvyer utan tydlig motivering  

Alla större avvikelser ska dokumenteras i *Decision Log*.

---

## Sammanfattning

Användarroller är en grundläggande del av *PulseCare*s design.  
Vårdpersonal och patienter har olika mål, förutsättningar och behov, vilket tydligt ska återspeglas i gränssnittets struktur och informationsnivå.

Styleguiden säkerställer att dessa skillnader är **medvetna, konsekventa och användarcentrerade**, snarare än resultatet av tillfälliga eller individuella designbeslut.

Nästa steg i wikin är **Designprinciper**, där de övergripande UX-riktlinjerna för hela *PulseCare* fastställs.
