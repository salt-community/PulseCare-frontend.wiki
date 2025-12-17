# UI-komponenter

Detta avsnitt beskriver de **UI-komponenter** som används i *PulseCare* samt hur de ska användas på ett konsekvent, tillgängligt och förutsägbart sätt. Komponenter är återanvändbara byggstenar som tillsammans utgör användargränssnittet.

Syftet med detta avsnitt är att säkerställa att samma typ av interaktion och presentation alltid löses på samma sätt, oavsett var i applikationen den förekommer.

---

## Syfte med komponentbiblioteket

UI-komponenterna ska:

- Vara återanvändbara och konsekventa  
- Stödja designprinciper och tillgänglighetskrav  
- Minska behovet av speciallösningar  
- Göra implementation snabbare och säkrare  
- Fungera lika bra för vårdpersonal och patienter  

Om en komponent inte finns dokumenterad här ska den **inte introduceras utan att dokumenteras först**.

---

## Struktur för komponentdokumentation

Varje komponent ska dokumenteras enligt samma struktur för att säkerställa tydlighet och jämförbarhet.

### Standardmall för komponenter

```md
## [Komponentnamn]

**Syfte**  
Kort beskrivning av vad komponenten används till.

**När ska den användas**
-  
-  

**När ska den inte användas**
-  
-  

**Variationer**
- Default  
- Hover  
- Focus  
- Disabled  
- Error (om relevant)  

**Beteende och interaktion**
-  
-  

**Tillgänglighet**
-  
-  

**Rollspecifika skillnader (om tillämpligt)**
-  
-  

**Exempel (valfritt)**
-  

Fyll i respektive avsnitt när komponenten designas och implementeras.

---

## Navigering

### Top navigation

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Active  
- Focus  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

**Rollspecifika skillnader**
-  

---

### Sidomeny

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Expanded  
- Collapsed  
- Active  
- Focus  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

**Rollspecifika skillnader**
-  

---

### Brödsmulor (Breadcrumbs)

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

## Knappar

### Primär knapp

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Hover  
- Focus  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Sekundär knapp

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Hover  
- Focus  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Tertiär / länk-knapp

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Hover  
- Focus  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Ikonknapp

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Hover  
- Focus  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

## Formulär

### Text input

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Focus  
- Error  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Select / Dropdown

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Open  
- Focus  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Checkbox

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Checked  
- Unchecked  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Radio button

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Selected  
- Unselected  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Toggle / Switch

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- On  
- Off  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Textarea

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  
- Focus  
- Error  
- Disabled  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

## Feedback och status

### Alerts

**Syfte**  
–

**Variationer**
- Success  
- Warning  
- Error  
- Info  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Inline feedback

**Syfte**  
–

**När ska den användas**
-  

**Variationer**
- Success  
- Error  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Loaders / Progress indicators

**Syfte**  
–

**Variationer**
- Indeterminate  
- Determinate  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Empty states

**Syfte**  
–

**När ska den användas**
-  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

## Datarepresentation

### Listor

**Syfte**  
–

**När ska den användas**
-  

**Variationer**
- Simple  
- With actions  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Tabeller

**Syfte**  
–

**När ska den användas**
-  

**Variationer**
- Sortable  
- Filterable  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Cards

**Syfte**  
–

**När ska den användas**
-  

**Variationer**
- Default  
- With actions  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Tags / Badges

**Syfte**  
–

**När ska den användas**
-  

**Variationer**
- Status  
- Category  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

## Dialoger och overlays

### Modal

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Small  
- Medium  
- Large  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Drawer / Side panel

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Left  
- Right  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---

### Tooltip

**Syfte**  
–

**När ska den användas**
-  

**När ska den inte användas**
-  

**Variationer**
- Default  

**Beteende och interaktion**
-  

**Tillgänglighet**
-  

---