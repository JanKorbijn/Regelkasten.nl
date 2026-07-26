DNS-INSTELLINGEN VOOR REGELKASTEN.NL
=====================================

Stel eerst in GitHub bij Settings > Pages de Custom domain in op:
regelkasten.nl

Voeg daarna bij de huidige domein-/DNS-beheerder de volgende records toe.
Verwijder of vervang bestaande A-records voor @ die naar de onderhoudspagina wijzen.
Laat MX-, SPF-, DKIM- en DMARC-records voor e-mail ongemoeid.

TYPE    NAAM/HOST    WAARDE
A       @            185.199.108.153
A       @            185.199.109.153
A       @            185.199.110.153
A       @            185.199.111.153
CNAME   www          VERVANG-DIT.github.io

Vervang VERVANG-DIT door de GitHub-gebruikersnaam of organisatienaam.
Voorbeeld: menrtech.github.io

Optioneel IPv6:
AAAA    @            2606:50c0:8000::153
AAAA    @            2606:50c0:8001::153
AAAA    @            2606:50c0:8002::153
AAAA    @            2606:50c0:8003::153

TTL: automatisch of 3600 seconden.
DNS-wijzigingen kunnen enige tijd nodig hebben voordat ze overal zichtbaar zijn.
Schakel in GitHub Pages daarna 'Enforce HTTPS' in.
