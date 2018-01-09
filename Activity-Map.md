Responsible: @Dani (vokod on Github). 
Feel free to tear it to pieces 😃  

I implemented the initial version according to @moncsi's design (blood_v1.jpg) on 08th of January.

The activity can show one or more blood donation locations on a fullscreen mapview. So far the locations are marked by a default GoogleMap marker.
Clicking on a marker pops up a little info about the location (name, address).

The activity has a FloatingActionButton with a "get directions" icon. If there is only one marker on the map, then clicking the FAB will open "Google Maps navigate to" activity with the marker's location as destination and the user's current location as starting location. If there are more markers, then first the user has to select a marker by clicking it. Clicking the FAB will open "Google Maps navigate to" activity, with the selected marker's address as destination and the user's current location as starting location.

The activity has a public static method to create its starter intent. Parameters are a Context, and a DonationPoint POJO, that can be null. Providing the DonationPoint, the activity will set itself up with one marker, with the data from the provided DonationPoint. Providing null as DonationPoint, the activity will set itself up, and get all the donation points from a repository (TODO).