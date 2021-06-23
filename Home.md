# Welcome to the pantryClient wiki!

### Pantry C'est quoi ? 
Pantry est un espace de stockage JSON en cloud pour de petits projets.

### pantryClient c'est quoi ?
PantryClient est un client Browser de Pentry.

### Comment ca fonctionne ?
Pentry est différent des base de donnée nosql, d'ailleur ce n'est qu'un espace de stockage JSON. Mais la flexibilité du JSON permet d'imaginer un client qui gèrera un espace pentry/document. Ce n'est pas encore le cas ici.

### Comment utiliser pantryClient ?

* `const pantryClient = (new pantry()).pantryClient;`
* `const client = new pantryClient("PANTRY_ID");`

> client.connect(async function(err) {
> * `console.log(`PantryClient est prêt.`);`
> * `console.log(client);`

> `  client.basket('carree').content(function(err,result){`
>     `if(err)throw err;`
>     `else console.log(result);`
> `});`

> * `  client.basket('carree').insert({test:"test"},function(err,result){`
> > >     `if(err)throw err;`
> > >     `else console.log(result);`
> >   `});`

> * `client.basket('carree').update({test:"lol"},function(err,result){`
> > >     `if(err)throw err;`
> > >     `else console.log(result);`
> >   `});`

> * `  client.basket('carree').delete(function(err,result){`
> > > `    if(err)throw err;`
> > > `    else console.log(result);`
> > > `  })`
> `});`