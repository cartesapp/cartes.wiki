# Comparaison entre POIs OpenMapTiles et catégories cartes.app

Comparaison réalisée le 6 février 2025

# Valeurs de class/subclass du schéma OpenMapTiles

Listes des class et subclass du layer POI dans le schéma OpenMapTiles.

Plus d'infos :
- https://openmaptiles.org/schema/#poi
- https://github.com/openmaptiles/openmaptiles/tree/master/layers/poi
  - valeurs récupérées dans le fichier mapping.yaml (car poi.yaml n'est pas à jour)

Les valeurs notées ✅​ ont une icone dans cartes.app. La comparaison a été faite avec [categories.yaml](https://github.com/cartesapp/cartes/blob/master/app/categories.yaml) et [moreCategories.yaml](https://github.com/cartesapp/cartes/blob/master/app/moreCategories.yaml) et pas avec les fichiers svg en eux-même (mais ça devrait revenir au même ?)

Les valeurs notées ⚠️ ont une icone dans cartes.app qui pourrait être utilisée si on la renommait.

## valeurs possibles dans class
- shop ✅​
- office
- town_hall
- golf ✅​
- fast_food ⚠️​ l'icone s'appelle fastfood
- park
- bus ✅​
- railway
- aerialway
- entrance
- campsite ⚠️​ l'icone s'appelle camping, et il y a aussi une subclass camp_site
- laundry
- grocery
- library ⚠️​ utiliser l'icone books ou book ?
- college
- lodging ✅​
- ice_cream ⚠️​ l'icone s'appelle ice-cream
- post ✅​ (mais ⚠️​ il existe aussi post_office)
- cafe ​​✅​
- school
- alcohol_shop
- bar
- harbor
- car
- hospital  ✅​
- cemetery
- attraction ✅​
- beer ✅​
- music ✅​
- stadium ✅​
- art_gallery
- clothing_store
- swimming ⚠️​ l'icone s'appelle swimming_outdoor, et il y a aussi une subclass swimming_pool
- castle
- atm
- fuel ⚠️​ l'icone s'appelle essence

## valeurs possibles dans subclass (par tag OSM)

Les valeurs de subclass sont les valeurs des tags : amenity, barrier, historic, information, landuse, leisure, railway, shop, sport, station, religion, tourism, aerialway, building, highway, office or waterway.

tiens bizarre, dans les listes ci-dessous il manque les tags : information, station et religion.

### aerialway
https://taginfo.geofabrik.de/europe:france/keys/aerialway
def_poi_mapping_aerialway: &poi_mapping_aerialway
  - station

### amenity
https://taginfo.geofabrik.de/europe:france/keys/amenity
def_poi_mapping_amenity: &poi_mapping_amenity
  - arts_centre
  - atm
  - bank ✅​
  - bar
  - bbq
  - bicycle_parking ⚠️​ l'icone s'appelle bicycle-parking
  - bicycle_rental
  - biergarten
  - bus_station
  - cafe ✅​
  - charging_station ⚠️​ l'icone s'appelle charging-station
  - cinema ✅​
  - clinic
  - college
  - community_centre
  - courthouse
  - dentist ⚠️​ l'icone s'appelle tooth
  - doctors ✅​
  - drinking_water ⚠️​ l'icone s'appelle water
  - fast_food
  - ferry_terminal
  - fire_station
  - food_court
  - fuel ⚠️​ l'icone s'appelle essence
  - grave_yard
  - hospital
  - ice_cream
  - kindergarten
  - library
  - marketplace
  - motorcycle_parking
  - nightclub
  - nursing_home
  - parking
  - pharmacy ✅​
  - place_of_worship
  - police ✅​
  - parcel_locker ✅​
  - post_box
  - post_office
  - prison
  - pub
  - public_building
  - recycling ✅​
  - restaurant ✅​
  - school
  - shelter
  - swimming_pool ⚠️​ l'icone s'appelle swimming_outdoor
  - taxi
  - telephone
  - theatre
  - toilets ✅​
  - townhall
  - university
  - veterinary ✅​
  - waste_basket

### barrier
https://taginfo.geofabrik.de/europe:france/keys/barrier
def_poi_mapping_barrier: &poi_mapping_barrier
  - bollard
  - border_control
  - cycle_barrier
  - gate
  - lift_gate
  - sally_port
  - stile
  - toll_booth

### building
https://taginfo.geofabrik.de/europe:france/keys/building
def_poi_mapping_building: &poi_mapping_building
  - dormitory

### highway
https://taginfo.geofabrik.de/europe:france/keys/highway
def_poi_mapping_highway: &poi_mapping_highway
  - bus_stop

### historic
https://taginfo.geofabrik.de/europe:france/keys/historic
def_poi_mapping_historic: &poi_mapping_historic
  - monument
  - castle
  - ruins

### landuse
https://taginfo.geofabrik.de/europe:france/keys/landuse
def_poi_mapping_landuse: &poi_mapping_landuse
  - basin
  - brownfield
  - cemetery
  - reservoir
  - winter_sports

### leisure
https://taginfo.geofabrik.de/europe:france/keys/leisure
def_poi_mapping_leisure: &poi_mapping_leisure
  - dog_park
  - escape_game
  - garden
  - golf_course
  - ice_rink
  - hackerspace
  - marina
  - miniature_golf
  - park
  - pitch ✅​
  - playground ✅​
  - sports_centre
  - stadium
  - swimming_area
  - swimming_pool ⚠️​ l'icone s'appelle swimming_outdoor
  - water_park

### office
https://taginfo.geofabrik.de/europe:france/keys/office
def_poi_mapping_office: &poi_mapping_office
  - accountant
  - advertising_agency
  - architect
  - association
  - bail_bond_agent
  - charity
  - company
  - construction_company
  - consulting
  - cooperative
  - courier
  - coworking ✅​
  - diplomatic
  - educational_institution
  - employment_agency
  - energy_supplier
  - engineer
  - estate_agent
  - financial
  - financial_advisor
  - forestry
  - foundation
  - geodesist
  - government
  - graphic_design
  - guide
  - harbour_master
  - health_insurance
  - insurance
  - interior_design
  - it
  - lawyer
  - logistics
  - marketing
  - moving_company
  - newspaper ✅​
  - ngo
  - notary
  - physician
  - political_party
  - private_investigator
  - property_management
  - publisher
  - quango
  - religion
  - research
  - security
  - surveyor
  - tax_advisor
  - taxi
  - telecommunication
  - therapist
  - translator
  - travel_agent
  - tutoring
  - union
  - university
  - water_utility
  - web_design
  - wedding_planner

### railway
https://taginfo.geofabrik.de/europe:france/keys/railway
def_poi_mapping_railway: &poi_mapping_railway
  - halt
  - station
  - subway_entrance
  - train_station_entrance
  - tram_stop

### shop
https://taginfo.geofabrik.de/europe:france/keys/shop
def_poi_mapping_shop: &poi_mapping_shop
  - accessories
  - alcohol
  - antiques
  - art
  - bag
  - bakery ✅​
  - beauty
  - bed
  - beverages
  - bicycle ✅​
  - books ⚠️​ l'icone s'appelle book
  - boutique
  - butcher ⚠️​ l'icone s'appelle meat
  - camera
  - car
  - car_repair
  - car_parts
  - carpet
  - charity
  - chemist
  - chocolate ✅​
  - clothes ✅​
  - coffee
  - computer
  - confectionery
  - convenience ✅​
  - copyshop
  - cosmetics
  - deli
  - delicatessen
  - department_store
  - doityourself
  - dry_cleaning
  - electronics
  - erotic
  - fabric
  - florist
  - frozen_food
  - furniture
  - garden_centre
  - general
  - gift
  - greengrocer
  - hairdresser ✅​
  - hardware
  - hearing_aids
  - hifi
  - ice_cream
  - interior_decoration
  - jewelry
  - kiosk
  - lamps
  - laundry
  - locksmith
  - mall
  - massage
  - mobile_phone
  - motorcycle
  - music
  - musical_instrument
  - newsagent
  - optician
  - outdoor
  - paint
  - perfume
  - perfumery
  - pet
  - photo
  - second_hand
  - shoes ✅​
  - sports
  - stationery
  - supermarket
  - tailor
  - tattoo
  - ticket
  - tobacco
  - toys
  - travel_agency
  - video
  - video_games
  - watches
  - weapons
  - wholesale
  - wine

### sport
https://taginfo.geofabrik.de/europe:france/keys/sport
def_poi_mapping_sport: &poi_mapping_sport
  - american_football
  - archery
  - athletics ✅​
  - australian_football
  - badminton
  - baseball
  - basketball ✅​
  - beachvolleyball
  - billiards
  - bmx
  - boules
  - bowls
  - boxing
  - canadian_football
  - canoe ✅​
  - chess
  - climbing ⚠️​ l'icone s'appelle hillclimbing
  - climbing_adventure
  - cricket
  - cricket_nets
  - croquet
  - curling
  - cycling
  - disc_golf
  - diving
  - dog_racing
  - equestrian ⚠️​ l'icone s'appelle horse_riding
  - fatsal
  - field_hockey
  - free_flying
  - gaelic_games
  - golf ✅​
  - gymnastics
  - handball ✅​
  - hockey
  - horse_racing
  - horseshoes
  - ice_hockey
  - ice_stock
  - judo ✅​
  - karting
  - korfball
  - long_jump
  - model_aerodrome
  - motocross
  - motor
  - multi
  - netball
  - orienteering
  - paddle_tennis
  - paintball
  - paragliding
  - pelota
  - racquet
  - rc_car
  - rowing
  - rugby
  - rugby_league
  - rugby_union ✅​
  - running
  - sailing
  - scuba_diving
  - shooting
  - shooting_range
  - skateboard ✅​
  - skating
  - skiing
  - soccer ✅​
  - surfing ⚠️​ l'icone s'appelle surf
  - swimming
  - table_soccer
  - table_tennis ✅​
  - team_handball
  - tennis ✅​
  - toboggan
  - volleyball
  - water_ski
  - yoga

### tourism
https://taginfo.geofabrik.de/europe:france/keys/tourism
def_poi_mapping_tourism: &poi_mapping_tourism
  - alpine_hut
  - aquarium
  - artwork ✅​
  - attraction ✅​
  - bed_and_breakfast
  - camp_site ⚠️​ l'icone s'appelle camping et la class s'appelle campsite ...
  - caravan_site
  - chalet
  - gallery
  - guest_house
  - hostel
  - hotel
  - information ✅​
  - motel
  - museum
  - picnic_site ⚠️​ l'icone s'appelle picnic
  - theme_park
  - viewpoint ✅​
  - zoo

### waterway
https://taginfo.geofabrik.de/europe:france/keys/waterway
def_poi_mapping_waterway: &poi_mapping_waterway
  - dock


# Noms des icones cartes.app si différents

Liste des icones disponibles dans cartes.app mais **dont le nom n'existe pas** dans le schéma OpenMapTiles

### categories
- water ⚠️ à renommer drinking_water
- tree

### more : restaurant
- fastfood ⚠️ à renommer fast_food
- pizza
- sushi
- veg

### more : bars et boissons
- cat
- cigarette
- bottle
- bubbletea
- water ⚠️ à renommer drinking_water
- tea

### more : commerces de bouche
- meat ⚠️ à renommer butcher
- bottle
- candy
- cheese
- ice-cream ⚠️ à renommer ice_cream
- honey (inactif car pas d'icone)
- fish
- grapes (pour primeur)
- farm (pour produits de la ferme)

### more : Loisirs
- beach

### more : santé
- tooth ⚠️ à renommer dentist
- nurse

### more : culture
- book ⚠️ à renommer en books ? ou en library ?

### more : tourisme
- picnic ⚠️ à renommer en picnic_site
- camping ⚠️ à renommer en campsite (class) ou en camp_site (subclass) ...

### more : déplacements
- train
- bicycle-parking ⚠️ à renommer en bicycle_parking
- bicycle-parking-secured
- bicycle_repair_station
- essence ⚠️ à renommer en fuel
- charging-station ⚠️ à renommer en charging_station
- compressed_air
- car_pooling
- mx_amenity_car_rental
- wheelchair

### more : sports
- gymnasium ⚠️ il existe gymnastics dans OMT mais c'est peut-être pas la même chose ?
- swimming_outdoor ⚠️ à renommer en swimming (class) ou swimming_pool (subclass) ...
- fitness_centre
- fitness_station
- horse_riding ⚠️ à renommer en equestrian
- iceskating
- hillclimbing ⚠️ à renommer en climbing
- surf ⚠️ à renommer en surfing