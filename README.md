# dev-11
Rapport – LAB 11 : GPS et Google Maps
Objectif
Créer une application qui affiche une carte Google Maps avec :

La position actuelle de l’utilisateur

Un marker qui se déplace en temps réel

Gestion des permissions (runtime)

Mise à jour automatique de la position

Partie 1 – Création du projet
Template : Google Maps Activity
Nom : GpsMapDemo

Partie 2 – Clé API Google Maps
Obtenir clé via Google Cloud Console

Activer Maps SDK for Android

Insérer dans google_maps_key (res/values/google_maps_api.xml)

Partie 3 – Permissions
AndroidManifest.xml :

xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
Demande runtime :

java
if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
    requestPermissions(new String[]{Manifest.permission.ACCESS_FINE_LOCATION}, 1001);
}
Partie 4 – Implémentation onMapReady()
java
public void onMapReady(GoogleMap googleMap) {
    mMap = googleMap;
    mMap.getUiSettings().setMyLocationButtonEnabled(true);
    mMap.setMyLocationEnabled(true);
    requestLocationUpdates();
}
Partie 5 – Location Updates avec FusedLocationProviderClient
java
private void requestLocationUpdates() {
    FusedLocationProviderClient client = LocationServices.getFusedLocationProviderClient(this);
    LocationRequest request = new LocationRequest.Builder(2000)
            .setMinUpdateDistanceMeters(0)
            .build();

    if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
        client.requestLocationUpdates(request, new LocationCallback() {
            @Override
            public void onLocationResult(LocationResult result) {
                Location location = result.getLastLocation();
                double lat = location.getLatitude();
                double lng = location.getLongitude();
                updateMap(lat, lng);
            }
        }, Looper.getMainLooper());
    }
}

private void updateMap(double lat, double lng) {
    LatLng position = new LatLng(lat, lng);
    mMap.clear();
    mMap.addMarker(new MarkerOptions().position(position).title("Vous êtes ici"));
    mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(position, 15f));
}
Partie 6 – Version propre (1 seul marker qui bouge)
mMap.clear() avant d’ajouter le nouveau marker

Caméra suit le mouvement si distance significative

Problèmes fréquents (et solutions)
Problème	Cause probable	Solution
Carte blanche	Clé API invalide / Maps SDK non activé	Vérifier clé + activer SDK
« For development purposes only »	Clé sans restriction ou empreinte SHA-1 manquante	Ajouter SHA-1 dans Google Cloud
Aucun marker	Permission refusée / GPS désactivé	Vérifier runtime + activer GPS
Position ne change jamais	minDistance trop élevée	Mettre 0 pour tests
Dialog GPS ne s’affiche pas	onProviderDisabled() mal implémenté	Utiliser LocationSettingsRequest.Builder
Synthèse des acquis
Compétence	Acquise
Afficher Google Maps	✅
Permissions runtime	✅
GPS (FusedLocationProviderClient)	✅
Marker dynamique	✅
Mise à jour temps réel
