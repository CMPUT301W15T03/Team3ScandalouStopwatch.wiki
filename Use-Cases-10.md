* Geolocation
|Case Name|UC 10.01.01|
|User Story|US 10.01|
|Test Cases|testHomeLocationSet() in UserGeolocationTest.java | 
|Participating Actors|Claimant|
|Goal|Be able to set a home geolocation|
|Trigger|Long click on user in the choose user screen |
|Precondition|Claimant opens app and long clicks on user|
|Postcondition|On success,the claimant sees home geolocation when he logs in as a user|
|Flow|1. Claimant opens app |
||2. Claimant long clicks user name|
||3.Claimant chooses between Gps or map to set location |
||4. Claimant sees the location when he signs in as user |  


|Case Name|UC 10.02.01|
|User Story|US 10.02|
|Test Cases|testSetLocationbyMap(), testSetLocationbyGPS() in UserGeolocationTest.Java|
|Participating Actors|Claimant|
|Goal|Be able to specify a geolocation assisted by gps or manually using a map|
|Trigger|Long click on user in the choose user screen|
|Precondition|Claimant opens app and long clicks on user|
|Postcondition|On success, the claimant sees home geolocation when he logs in as a user|
|Flow|1. Claimant opens app |
||2. Claimant long clicks user name|
||3.Claimant chooses between Gps or map to set location |
||4.If claimant choose GPS, phone gps will set location|
||5. If claimant choose map, Google maps with appear |
||6. Claimant choose location|
||7.Claimant sees the location when he signs in as user |  

|Case Name|UC 10.03.01|
|User Story|US 10.03|
|Test Cases|testListSetDestination in UserGeolocationTest.Java|
|Participating Actors|Claimant|
|Goal|Be able to view any set or attached geolocation usign a map when setting destination location|
|Trigger|Claimant chooses to input a new destination on a claim|
|Precondition|claimant starts new claim|
|Postcondition|On success, claimant sees list of destinations in the claim|
|Flow|1. Claimant starts new claim|
||2. Claimant clicks add Destination button|
||3. List of destinations appear and a map with the places|
||4.Claimant chooses destination based on the map|  


|Case Name|UC 10.03.02|
|User Story|US 10.03|
|Test Cases|testListSetGeolocations in UserGeolocationTest.Java|
|Participating Actors|Claimant|
|Goal|Be able to view any set or attached geolocation usign a map when setting home location|
|Trigger|Long click on user in the choose user screen|
|Precondition|Claimant opens app and long clicks on user|
|Postcondition|On success,claimant sees home geolocation when he logs in as a user|
|Flow|1.  Claimant opens app|
||2.  Claimant long clicks user name|
||3. Claimant choose map, Google maps with appear |
||4. Claimant sees list of geolocations|
||5.Claimant chooses location|



