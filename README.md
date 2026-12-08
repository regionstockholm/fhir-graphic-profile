# Region Stockholms grafiska profil för FHIR

En mall för IG Publisher som lägger Region Stockholms färger, typsnitt och logotyp ovanpå `fhir2.base.template`. Mallen bygger på [Ineras grafiska profil](https://github.com/Inera-AB/inera-fhir-graphic-profile), med profilfiler från Region Stockholms [FHIR IG-mall](https://github.com/regionstockholm/Region-Stockholm-FHIR-IG-Template/tree/main/input).

## Användning

Ange mallen i IG:ns `ig.ini`:

```ini
[IG]
ig = fsh-generated/resources/ImplementationGuide-<id>.json
template = https://github.com/regionstockholm/fhir-graphic-profile/tree/main
```

IG Publisher hämtar mallen vid varje bygge. Använd en versionsref i stället för `main` när en sådan har publicerats och en stabil version önskas.

Ta bort eventuella lokala `input/includes/fragment-css.html` och `input/includes/fragment-header.html` för att använda mallens fragment. Lokala fragment ersätter mallens. Bilder kan refereras som `assets/images/<filnamn>`.

Mallen innehåller även `includes/menu.xml` från Region Stockholms IG-mall. Den menyn länkar till sidorna i den mallen; en IG med andra sidor bör ha en egen `input/includes/menu.xml` som ersätter den.

## Ändra och testa profilen

Ändra `content/assets/css/region-stockholm.css`, bilderna i `content/assets/images/` eller fragmenten i `includes/`. Testa ändringen genom att peka en IG:s `ig.ini` på en branch av detta repository och bygga IG:n med IG Publisher. Branchnamnet får inte innehålla `/`, eftersom Publisher delar upp URL:en på snedstreck. Vid lokal testning kan man även ange en lokal sökväg, exempelvis `template = ../fhir-graphic-profile`. Kontrollera logotyp, favicon, färger, typsnitt och meny i den genererade IG:n.

Höj `version` i `package/package.json` vid en ny release och publicera en versionstagg. Mallen innehåller bara CSS, HTML-fragment och bilder, inga skript.

## Innehåll

| Sökväg | Innehåll |
|---|---|
| `package/package.json` | Mallens identitet, version och basmall `fhir2.base.template#current` |
| `includes/fragment-css.html` | Laddar stilmall och favicon |
| `includes/fragment-header.html` | Region Stockholms logotyp ovanför menyn |
| `includes/menu.xml` | Menyn från Region Stockholms IG-mall |
| `content/assets/css/region-stockholm.css` | Färger, typsnitt och layout |
| `content/assets/images/` | Logotyper och favicon |