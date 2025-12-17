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
