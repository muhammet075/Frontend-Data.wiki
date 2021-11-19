# Inwoners Nederland

Met een opgezette NodeJS Server heb ik een API `gefetcht`. De API (https://countriesnow.space/api/v0.1/countries/population), gaat over landen en dan per land informatie. Ik heb data over Nederland uit de API gehaald, Nederland was nummer 186 in de lijst dus heb ik met `[185]` Nederland kunnen definiëren. Ik heb de inwoners aantal van de afgelopen jaren van Nederland opgehaald en het in een nieuwe array gestopt. De array heb ik vervolgens gestuurd naar mijn `EJS` pagina.

Ook in mijn script heb ik met EJS de nieuwe array gevuld met data uit de API.<br/>
`var myData = [<%for (i = 49; i < nieuwData.length; i++) {%><%= nieuwData[i].value %>,<%}%>];`

Met EJS heb ik met een loop de inwoners van Nederland van 1960 tot en met 2018 in een lijst weergegeven.

Met D3 heb ik een een cirkel vergelijking gemaakt. Ik heb de inwoneraantal van de afgelopen 10 jaar in een nieuwe `array` gepusht en daarmee heb ik een cirkel vergelijking gemaakt.
