Bij het kopje "[Wat heb ik geleerd aan de hand van de JS-Lessen?](https://github.com/TygoWolven/Sprint10-11-12-JS-Fundamentals/wiki/Wat-heb-ik-geleerd-aan-de-hand-van-de-JS%E2%80%90lessen%3F)" heb ik korte notities gemaakt van wat er is behandeld bij de JS-Fundamentals. Bij dit kopje ga ik echter noteren wat ik hiervan heb kunnen toepassen bij mijn leertaken. Dit ga ik behandelen per hoofdstuk voor de duidelijkheid.

## Hoofdstuk 1: ``Basic Functions`` 
Om te beginnen bij het eerste hoofdstuk, hiervan heb ik nog niets weten toe te passen in mijn projecten. Simpelweg omdat ik nog niks heb hoeven optellen of vermenigvuldigen, dit is namelijk alles wat er in het eerste hoofdstuk werd besproken.

## Hoofdstuk 2: ``Strings I`` 
Hoofdstuk 2 was wel een nuttig hoofdstuk, dit gaat om strings. Strings maak je door de ``"`` en ``'`` icoontjes te gebruiken. Alle tekst die hier binnen staat zal gezien worden als string. Zo heb ik dit bijvoorbeeld ingezet bij het maken van functies.
````JS
function startAnimation (){
	planeIcon.classList.add('planeAnimation')

	buttonText.textContent = "Uw vraag is verstuurd!"
}
````

## Hoofdstuk 3: ``Numbers`` 
Dit hoofdstuk ging over het algemene gebruik van cijfers binnen Javascript. Zo heb ik cijfers weten te gebruiken om de lengte van een titel af te hakken. Zo vertel ik dat als de titel langer is dan 18 letters, hij deze moet slicen en er vervolgens 3 puntjes achter moet zetten.

````EJS
<h3 class="capsLock">
    <%= database.title.length > 18 ? database.title.slice(0, 18) + '...' : database.title %>
</h3>
````

## Hoofdstuk 4: ``Variables`` 
Hoofdstuk 4 is het hoofdstuk van de variabelen. Hierbij hebben we het over ``let`` en ``const`` om variabelen aan te maken. Hier maakt elke developer oneindig gebruik van, dus ik ook! Hierbij een paar voorbeelden waar ik deze heb ingezet.

````JS
const listVraag = document.getElementById('listVraag'),
      listAanbod = document.getElementById('listAanbod')
````
````JS
let form = document.querySelector('form.like')
````

## Hoofdstuk 5: ``Conditions`` 
Dit hoofdstuk heeft mij geholpen bij het opzetten van ``if`` & ``else`` statements. Zo heb ik met het gebruik van ``conditions`` bepaalde regels code laten uitvoeren. Kijk bijvoorbeeld bij de tweede functie, hier heb ik geschreven dat als de _value_ 1 is dat die code uitgevoerd moet worden. Maar als de _value_ 2 is moet de andere code uitgevoerd worden.

````JS
	}).then(function(responseHTML) {
		if (document.startViewTransition) {
			document.startViewTransition(function() {
				document.querySelector('.likes').outerHTML = responseHTML
			});
		} else {
			document.querySelector('.likes').outerHTML = responseHTML
		}
		form.classList.remove('is-loading')
	});
````

````JS
function showList(val) {
    if(val==1) {
        listVraag.style.display='grid'
        listAanbod.style.display='none'
		vraagTitle.style.display='block'
		aanbodTitle.style.display='none'
    } if(val==2) {
        listVraag.style.display='none'
        listAanbod.style.display='grid'
		vraagTitle.style.display='none'
		aanbodTitle.style.display='block'
    }
}
````

## Hoofdstuk 6: ``Arrays I`` 
Een heel hoofdstuk over arrays. Dat is nog eens handig om de kennis wat op te spijkeren. Zo heb ik uit dit hoofdstuk geleerd dat je elementen een array in kunt pushen aan de hand van ``.push``, maar ook hoe je elementen selecteerd uit een array.  

````JS
app.get('/vraag-aanbod/:serviceId', function(request, response) {
	fetchJson('https://fdnd-agency.directus.app/items/dh_services?filter={"id":' + request.params.serviceId + '}').then((serviceDetail) => {
		response.render('service', {service: serviceDetail.data[0]})
	})
})
````
<br>
In dit kleine stukje selecteer ik dus het eerste element uit de array.

````JS
{service: serviceDetail.data[0]}
````
<br>
In deze code heb ik een POST-Route gemaakt die een bericht pusht naar een arrray genaamt 'questions'.

````JS
app.post('/contact', async function (request, response) {
	questions.push(request.body.info)
	
	await new Promise(resolve => setTimeout(resolve, 1200))

	response.redirect(303, '/completed')
})
````

````JS
questions.push(request.body.info)

````

Verder kun je ook door arrays heen loopen met een ``forEach`` loop. Dit heb ik ook toegepast in 1 van mijn laatste projecten aan de hand van EJS. De gehele content binnenin deze loop laat ik even weg voor de overzichtelijkheid.

````EJS
      <ul id="listVraag">
        <% hallenData.forEach(function(database) { %>
          <% if (database.type == 'vraag' ) { %>
>           <li class="activityItem">
            </li>
          <% } %>
        <% }) %>
      </ul>
```` 

## Hoofdstuk 7: ``Arrays II & Callbacks``
Dit hoofdstuk is een vervolg op Hoofdstuk 6. Alleen hier krijg je meerdere functies te zien die je kunt gebruiken bij Arrays. Zo heb ik geleerd over de volgende functies:
- ``.filter`` met deze functie krijg je een gefilterde array terug
- ``.find`` met deze functie krijg je een los item uit een array terug
- ``.map`` met deze functie kun je content binnen een array transformeren
- ``.includes`` met deze functie kun je kijken of een array een item bezit
- ``.join`` met deze functie bepaal je wat er tussen array items komt te staan na een stringify

Ik vond dit een vrij uitdagend hoofdstuk om te maken. Zo had ik bijvoorbeeld moeite met de opdracht "Classroom Project I". Hierin moest je meerdere functies maken met elke een verschillende bedoeling. Maar bij een latere functie moest je weer gebruik maken van een eerdere functie. Zo bleef je experimenteren met nieuwe dingen.

## Einde
En zo heb ik alle hoofdstukken afgerond van de free-trial!

<img width="300" src="https://github.com/user-attachments/assets/da6c0f0e-caec-4a0c-9124-0e52ec794dc6">
