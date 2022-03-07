## Vercel
Ik dacht in eerste instantie te gaan voor Vercel. Een oud klasgenoot raadde dat aan. Het leek makkelijk, maar ik bleef maar terecht komen op een 404 page. Omdat de rest van mijn huidige klasgenoten gekozen hadden voor Heroku ben ik daar toch op overgestapt omdat dat makkelijker (samen)werkt. 

## Heroku
Ook heroku ging niet van zijn leien dakje. Via dashboard probeerde ik mijn repo te verbinden en daar bleef maar staan "Your app was successfully deployed." en vervolgens als ik de pagina opende bleef hij lang laden en daarna kreeg ik een application error fout. 
Hierom heb ik mijn klasgenoten om hulp gevraagd. Uiteindelijk bleek ik `app.use('/static', express.static(path.join(__dirname, 'static')));` moeten veranderen en deze regel `const path = require('path');` toevoegen en toen deed hij het! 😁