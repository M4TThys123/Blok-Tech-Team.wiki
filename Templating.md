De templating engine waar wij voor dit project gebruik van gaan maken is Handlebars. Deze egine is gemakkelijk in gebruik doordat het lijkt op HTML. Om data in te laden moet dit alleen meegeven worden aan de render in de index.js file:

```Node.js
res.render('chat', {lastItem});
```

Als de data afgebeeld moet worden kan dus de data verstuurd worden via de res.render waarna het in de view aangeroepen kan worden. Dit wordt gedaan als volgt:

```Handlebars
{{ variabelNaam }}
```

