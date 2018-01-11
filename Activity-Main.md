Responsible: [Arcfej](member-arcfej)

Main entry point of the App. If this is the first start, calls the OnboardActivity immediately.

Content:
* welcome the user when this is the first launch of the app
* counter (when is it possible to donate?)
* short list of nearby locations. If the user clicks on one of them, it navigates her/him to the [MapActivity](Activity-Map)

Classes:
* A `RecyclerView.Adapter` with a list of `DonationPoint` objects. It can be used elsewhere in the program after some modifications