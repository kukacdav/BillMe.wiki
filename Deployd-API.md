Veškeré objekty, jejichž data je nutné v aplikaci perzistovat, jsou ukládány na serverové části aplikace, na serveru deployd. Deployd implicitně poskytuje API pro základní **RESTové operace** s kolekcemi. Pokud však chceme na serveru provádět složitější logiku, jako například spojování více tabulek, je nutné definovat si vlastí události, které lze navázat na jednotlivé RESTové operace základního API.

## ACCOUNT - GET
Při inicializaci aplikace je potřeba ze serverové části získat řadu potřebných dat. Jedná se o uživatelovi kontaktní údaje, uživatelovi *Requesty* a *Platby*. Navíc ke každému *Requestu * a *Platbě* je potřeba získat také informace o majiteli účtu (jeho jméno například). Tyto informace bychom mohli requesty na každou tabulku zvlášť, avšak režie spojená s komunikací by byla značně neefektivní.

Z tohoto důvodu je lepší rozšířit si základní API kolekce *Account*, konkrétně pro operaci **GET**, o spojení několika tabulek následujícím způsobem:

    `
dpd.payment.get({accountInitiator: this.id}, function(result){
   this.outcomingPayments = result; 
});

dpd.payment.get({accountReciever: this.id}, function(result){
   this.incomingPayments = result; 
});

dpd.request.get({accountInitiator: this.id}, function(result){
   this.outgoingRequest = result; 
});

dpd.request.get({accountReciever: this.id}, function(result){
   this.incomingRequest = result; 
});    `