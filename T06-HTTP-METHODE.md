# ****Anzeigen von Daten – GET****
Ein entsprechendes URL-Request würde so aussehen:
http://localhost:3000/api/reservations


Der entsprechende Code um eine Response in POSTMAN zu bekommen ist folgendes: 

//GET-Request um eine Buchung anzuzeigen
app.get('/api/reservations/:id', (req, res) => {
    const reservation = reservations.find(c =>  c.id === parseInt(req.params.id));
    if (!reservation) res.status(404).send('The reservation with the given ID was not found.');
    res.send(reservation);
});



# ****Erzeugen von Daten: POST****


Ein entsprechendes URL-Request würde so aussehen:
http://localhost:3000/api/reservations
Mit diesem Body_Request,

{
"name": "Vanou"
}
 Antwort den Server mit dem Id des neuen Objekts
Der entsprechende Code mit ExpressJs um eine Response in POSTMAN zu bekommen ist folgendes: 

app.post('/api/reservations', (req, res) => {

    if(!req.body.name || req.body.name.lengt < 3) {
        //400 Request
         res.status(400).send(' Name is required and should be minimum 3 characters.');
         return;
    };

    const reservation = {  //ich benutze einen const, weil ich ja brauche das objekt reservation später nicht mehr zurückzusetzen
        id: reservations.lenght + 1,
        name: req.body.name
    };
    reservations.push(reservation);
    res.send(reservation);
});



# ****Delete von Daten – DELETE****
Ein entsprechendes URL-Request würde so aussehen:
http://localhost:3000/api/reservations/6
Der entsprechende Code um eine Response in POSTMAN zu bekommen ist folgendes: 


app.delete('/api/reservations/:id', (req, res) => {

    //  Look up the reservavtion
    // Not existing, return 404 Error

    const reservation = reservations.find(c => c.id === parseInt(req.params.id));
    if(!reservation) res.status(404).send('The reservation with the given Id was not found');

    // To Delete
    // We store the index in a constant, we find the index of the reservation in the reservation array
    const index = reservations.indexOf(reservation);
    reservations.splice(index, 1); // With the splice_Method we go to the index and remove one Object from our reservation array

    // Return the deleted reservation
    res.send(reservation);
});

# ****Ändern von Daten – PUT****
Ändern von Daten – PUT
Ein entsprechendes URL-Request würde so aussehen:
http://localhost:3000/api/reservations
Mit diesem Body_Request,
{ "firstname": "Manou"} 
Antwort den Server mit dem neuen Objekt
Der entsprechende Code mit ExpressJs um eine Response in POSTMAN zu bekommen ist folgendes:  
 

app.put('/api/reservations/:id', (req, res) => {

    // look up the reservation

    const reservation = reservations.find(c => c.id === parseInt(req.params.id));
    if(!reservation) res.status(404).send('The reservation with the given Id was not found');


    // if not existing, return 404 Statuscode
    // if existing, validate
    // if invalid, return 404 Statuscode


    reservation.name = req.body.name;  // update the reservation
    res.send(reservation);            // and return the updated reservation to the client

});

