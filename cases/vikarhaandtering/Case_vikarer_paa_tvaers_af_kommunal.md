# Case: Håndtering af vikarer på tværs af kommunale systemer

## Status

Case til analyse og drøftelse.

Det beskrevne løsningsforslag er en arkitekturhypotese og ikke en besluttet OS2-arkitektur.

## Formål

Denne case dokumenterer et konkret kommunalt behov, hvor en arbejdsgang går på tværs af organisatoriske systemer, identitets- og adgangsstyring samt fagsystemer.

Vikarhåndtering anvendes som konkret eksempel, men formålet er at identificere et mere generelt behov, som kan være relevant for fælles arkitektur og fælles komponenter i OS2.

## Problemstilling

Kommuner har behov for at kunne oprette og administrere vikarer, så de nødvendige oplysninger og adgange bliver tilgængelige i relevante it-systemer.

På blandt andet omsorgsområdet er der behov for, at dette kan ske hurtigt og i nogle tilfælde hele døgnet. Samtidig skal krav til blandt andet sikkerhed, dokumentation og rettighedsstyring overholdes.

Processen involverer typisk flere systemer og organisatoriske ansvarsområder. Det kan blandt andet være:

- OS2mo eller OS2sofd
- kommunens IDM/IAM-løsning
- systemer til rettighedsstyring
- et eller flere fagsystemer

Ejerskab og administration af de centrale systemer ligger typisk andre steder i organisationen end hos de medarbejdere, som har det konkrete behov for at få en vikar oprettet og gjort arbejdsdygtig.

Der findes forskellige lokale modeller for at håndtere dette.

Et eksempel er at anvende eksisterende fælles vikarbrugere og styre, hvem der på et givent tidspunkt har adgang til dem. En anden model er at oprette og efterfølgende nedlægge den enkelte vikar og distribuere de nødvendige oplysninger og rettigheder til de relevante systemer.

De forskellige behov og systemlandskaber kan medføre, at integrationer, regler og funktionalitet etableres lokalt eller som en del af de enkelte systemer.

## Eksempel på scenario

En leder på et kommunalt fagområde får behov for en vikar til en vagt med kort varsel.

Lederen skal kunne registrere de nødvendige oplysninger om vikaren og angive, hvor og hvornår personen skal arbejde.

Herefter skal de nødvendige processer gennemføres på tværs af kommunens systemlandskab. Afhængigt af den lokale arkitektur kan det eksempelvis indebære:

1. registrering eller oprettelse af personen
2. etablering af en digital identitet
3. tildeling af relevante roller og rettigheder
4. overførsel af oplysninger til relevante fagsystemer
5. aktivering på det relevante tidspunkt
6. ændring eller fjernelse af rettigheder efter vagtens ophør
7. eventuel efterfølgende nedlæggelse af den midlertidige identitet

Den medarbejder, der igangsætter processen, bør ikke nødvendigvis behøve at kende eller anvende alle de bagvedliggende systemer.

## Det generelle arkitekturbehov

Vikarhåndtering er ét eksempel på et mere generelt behov:

> En forretningshændelse i ét system eller én organisatorisk kontekst skal kunne udløse dokumenterede og kontrollerede handlinger på tværs af flere systemer.

Det kan eksempelvis være oprettelse, ændring eller nedlæggelse af personer, organisatoriske tilknytninger, roller og rettigheder.

Hvis hver enkelt løsning selv skal implementere integration og proceslogik mod alle relevante systemer, opstår der risiko for:

- punkt-til-punkt-integrationer
- overlappende funktionalitet
- tæt kobling mellem systemer
- lokale specialløsninger
- gentagelse af integrationsarbejde på tværs af kommuner
- at forretningsregler bliver bundet til bestemte produkter eller leverandører

Casen rejser derfor spørgsmålet, om nogle af disse kapabiliteter med fordel kan etableres som fælles arkitektur eller fælles komponenter.

## Muligt løsningsprincip

Et muligt arkitekturprincip er at adskille:

1. **forretningssystemerne**, hvor behov og hændelser opstår
2. **integration**, som transporterer og transformerer data mellem systemer
3. **regler og automatisering**, som beskriver hvad der skal ske og hvornår
4. **kildesystemer og fagsystemer**, som fortsat ejer deres respektive data og funktionalitet

I stedet for at OS2mo, OS2sofd eller et andet produkt udvikler direkte integrationer til alle relevante systemer, kan integrationerne etableres gennem en fælles integrationsmekanisme.

Konceptuelt:

    [Forretningssystem]
            |
            v
      [Hændelse/API]
            |
            v
    [Regler/automatisering]
            |
            v
    [Fælles integration]
       /      |       \
      v       v        v
    IDM     OS2xx    Fagsystem

Det enkelte system bevarer dermed sit ansvar og ejerskab, mens integration og orkestrering i højere grad kan genbruges.

## Mulige fælles kapabiliteter

Casen peger foreløbigt på behov for at undersøge følgende fælles kapabiliteter:

### Integration

En fælles mekanisme til at forbinde systemer via dokumenterede og standardiserede grænseflader.

Det bør undersøges, om denne kapabilitet kan baseres på en eksisterende moden open source-komponent frem for udvikling af en OS2-specifik integrationsmotor.

### Connectors

Genanvendelige og dokumenterede forbindelser til systemer og datakilder, som anvendes på tværs af kommuner.

Connectors bør så vidt muligt udvikles og vedligeholdes i fællesskab.

### Hændelser

En fælles måde, hvorpå systemer kan meddele relevante ændringer uden at kende de systemer, der efterfølgende skal reagere på dem.

Eksempel:

`Vikar oprettet` → andre komponenter kan reagere på hændelsen.

### Regler og automatisering

Mulighed for at beskrive processer som regler eller workflows uden at gøre dem til en integreret del af et bestemt fagsystem.

Eksempel:

> Når en vikar oprettes med en vagt fra tidspunkt A til B, etableres de nødvendige identiteter og rettigheder før A og fjernes igen efter B.

Regler og automatisering bør så vidt muligt kunne beskrives i åbne og dokumenterede formater.

## Anvendelse på vikarscenariet

Med denne arkitektur kunne et OS2-produkt eller et andet kommunalt system registrere det forretningsmæssige behov:

> "Denne person skal fungere som vikar i denne organisatoriske enhed fra tidspunkt A til tidspunkt B."

Systemet behøver ikke nødvendigvis selv at vide:

- hvilket IDM/IAM-system kommunen anvender
- hvilke fagsystemer vikaren skal oprettes i
- hvordan brugeren teknisk etableres
- hvordan rettigheder tildeles
- hvordan oplysninger efterfølgende fjernes

Disse handlinger kan i stedet bestemmes af kommunens regler og gennemføres via fælles integrationsmekanismer og connectors.

Dermed kan samme forretningsfunktion potentielt anvendes i kommuner med forskellige underliggende systemlandskaber.

## Hvad løsningsforslaget ikke fastlægger

Casen dokumenterer ikke, at der skal etableres ét centralt OS2-system til integration eller automatisering.

Der skal blandt andet tages stilling til:

- om behovet bedst løses gennem én eller flere fælles komponenter
- hvilke eksisterende open source-komponenter der kan anvendes
- om komponenterne skal drives centralt eller distribueret hos den enkelte myndighed
- hvilke standarder og protokoller der skal anvendes
- hvor regler og procesansvar skal placeres
- hvordan sikkerhed, autorisation, logging og audit håndteres
- hvordan eksisterende IDM/IAM- og integrationsplatforme indgår
- hvilke dele der reelt giver værdi at standardisere på tværs af OS2

## Perspektiv

Værdien af casen ligger derfor ikke primært i at finde en fælles OS2-løsning til vikarer.

Vikarhåndtering fungerer som en konkret prøve på et bredere arkitekturspørgsmål:

**Hvordan gør OS2 det muligt at bygge forretningsfunktionalitet, der kan indgå i forskellige kommunale systemlandskaber, uden at hvert OS2-produkt skal udvikle og vedligeholde sine egne integrationer og automatiseringer?**

Hvis dette behov går igen i flere cases, kan det være grundlag for at definere fælles arkitekturprincipper, integrationsmønstre og eventuelt fælles komponenter i OS2.