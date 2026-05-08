## Johnny's Burger
URL: https://johnnys.nl/


De website die ik heb getest is Johnny's Burger, een fastfood keten in de buurt. Je kan op hun site eten bestellen.
<img width="1900" height="866" alt="image" src="https://github.com/user-attachments/assets/73032f7d-f05d-46ef-8214-6f610838d054" />


(Toon screenshots van het Lighthouse Performance testresultaat voor Mobile, Desktop, de Core Web Vitals Assessment van PageSpeed Insights (als die beschikbaar is) en de waterfall chart van WebPageTest.)

Ik ga de lighthouse performance test doen voor mobile en desktop.

Op mobile:
<img width="362" height="277" alt="image" src="https://github.com/user-attachments/assets/05299f1d-0fe5-46b5-b317-56ca3b7a4c74" />
<img width="299" height="281" alt="image" src="https://github.com/user-attachments/assets/d5b6a69a-6136-42c3-9955-3ffbbb0c6268" />
<img width="941" height="377" alt="image" src="https://github.com/user-attachments/assets/ff0bd7a1-3b78-44ae-bcca-d380a15914d5" />

De LCP is het enige wat slecht is.

<img width="943" height="562" alt="image" src="https://github.com/user-attachments/assets/f973e487-857c-4bd0-9f6b-11b7d97ee6f8" />

- De website bevatte veel grote foto's die ervoor zorgen dat het trager inlaadt bij het opstarten. Je kan deze foto's misschien optimaliseren voor performance of andere foto's gebruiken.
<img width="716" height="585" alt="image" src="https://github.com/user-attachments/assets/30ffa15c-f43b-42e3-9d92-53006a7dd54e" />

En een paar passsed audits zijn:
- Weinig dubbele javascript, dit zorgt voor betere performance.
- Weinig onnodige css
- images met specifieke width en height om zo layout shifts te verminderen.

Op desktop:

<img width="323" height="287" alt="image" src="https://github.com/user-attachments/assets/594ac675-b1f8-433f-bff1-fa9b3df2db3b" />
<img width="648" height="352" alt="image" src="https://github.com/user-attachments/assets/6ef27d1a-74e7-4319-8bc1-1ab81f2084d2" />

Op desktop krijgt de website een perfecte score op performance, dus ze hebben zich gericht op desktop gebruikers.

<img width="821" height="358" alt="image" src="https://github.com/user-attachments/assets/f1f98d3b-26ff-4ad5-9a57-6c37bc9402da" />

Je ziet hier dat de problemen van de images die de lage score veroorzaken op mobile er niet zijn op desktop. Het probleem is dus de images die niet geoptimaliseerd zijn voor mobile ook. 



PageSpeed Insights:

<img width="1220" height="627" alt="image" src="https://github.com/user-attachments/assets/b7c519f1-c20f-42c5-b42e-d08abd566979" />
<img width="1293" height="622" alt="image" src="https://github.com/user-attachments/assets/ff31c21e-1a70-4678-8a30-c08190893228" />

Je ziet dat op bijna elk vak de tijd hoger is op mobile dan op desktop.


WebPageTest

Deze werkte niet bij mij
