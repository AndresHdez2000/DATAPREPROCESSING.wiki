 #Welcome to the DATAPREPROCESSING wiki!
## GOOGLE API TUTORIAL
### Get Started
Here we are going to be working with the Google API and for this, we have to follow some steps.
There two requirements before we move on...
1) To have a Credit Card
2) To have an internet connection

Now that you know if you can do it lets begin.
The first thing you have to do is to get in the google platform "https://cloud.google.com/"
Once you are on the page you will need to click in some spaces in order to get where we want to get, fo begin with it you will have to click on the "menu" and then click on "API and Services", one you are in that page you have to click on the "API Place" section. Then you will have to facilitate the section. Once you have habilitated the section, you will have to proceed to create an API credential, by doing this you will have your API key.

#### key steps:
    + get in "https://cloud.google.com/" and log in
    + Click in the menu
    + Click in APY AND SERVICES
    + Open the library
    + Select the API places
    + Habilitated 
    + Click "credentials"
    + Copy your API Key

![[THE KEY SPCTION]](https://miro.medium.com/max/391/1*ZSzcMPfvBcv4ShZYgy5_Dg.png)


## ONCE YOU HAVE YOUR API KEY
The API key is going to be a critic in the whole tutorial this is because is going to provide us the access to the information that we want to solicitate. 

There are going to be some functions that will need some inputs that are very easy, and some of them are going to require an specific structure, make sure to read, how you have to put your inputs, otherwise you wont be able to move on and you will get stuck in the same stuff
LET'S START WITH THE FUNCTIONS!
## FUNCTIONS

#### FIND PLACES NEARBY (FROM A GIVEN POINT IN THE SPACE)
def search_nearby_places(lat, lon, radius, key):
'''
    DESCRIPTION: The Funciton is going to search the restaurants that are around the given point
'''
    INPUT: The input will be numbered in the first 3 sections and a string in the last one
'''
    OUTPUT: A dictionary in with several keys, "results" are going to have the information about the restaurants
'''    
    ERROR: In the key, or with the internet
   
    
    url = 'https://maps.googleapis.com/maps/api/place/nearbysearch/json?&location={},{}&radius={}&type=restaurant&key={}'.format(lat, lon, radius, key)
    res = requests.get(url)
    data_json = json.loads(res.content)
    return data_json



#### FIND THE PLACE (YOU WILL NEED SOME INFO)
def PlaceIdFinder(key, input, location):
'''    
    DESCRIPTION: The Function is going to search what is in the place_id by using the Name as a reference, and the location
    '''
    INPUT: The input will be the key with the name of the place and finally the location in a tuple
    '''
    OUTPUT: The output will be a dictionary with the key 'candidates' and the place_id
    '''
    ERROR: In the key, or with the internet
    
    
    
    location = list(location)
    url = 'https://maps.googleapis.com/maps/api/place/findplacefromtext/json?&key={}&input={}&inputtype=textquery&locationbias=point:{},{}&fields=place_id'.format(key, input, location[0],location[1])
    res = requests.get(url)
    data_json = json.loads(res.content)
    return data_json
    

#### FINDING THE REVIEWS IN MULTIPLE LANGUAGES

def find_reviews(key, place_id, lenguage):
    '''
    DESCRIPTION: The fucntion will get the reviews of an specific place, it will have paremeters to decide which language
    '''
    INPUT: The key of the API, the place_id given by the other funciton, and the language with the word-code
    '''
    OUTPUT: The ouput will be a dictionary with the 'result' key, and to get into the reviews we will need another important key which is 'review'
    '''
    ERROR: In the key, or with the internet
    

    url = 'https://maps.googleapis.com/maps/api/place/details/json?key={}&place_id={}&language={}&result=reviews[author_name, language, rating, text, time]'.format(key, place_id, lenguage)
    res = requests.get(url)
    data_json = json.loads(res.content)
    return data_json
 
 #### FINDING SIMILAR PLACES IN A GIVEN AREA
 
 def find_similar(lat, lon, radius, key):
        '''
    DESCRIPTION: The Funciton is going to give us the restaurants that are like the one selected, the order is going to be by prminence googl's fucntion
    '''
    INPUT: The input will the longitude and the latitude(one for each), the radius, and the API Key
    '''
    OUTPUT: A dictionary in with several keys, 'results' is going to contain all the informaiton
    '''
    ERROR: In the key, or with the internet
    
    '''
    url = 'https://maps.googleapis.com/maps/api/place/nearbysearch/json?&location={},{}&radius={}&type=restaurant&key={}&result=rankby'.format(lat, lon, radius, key)
    res = requests.get(url)
    data_json = json.loads(res.content)
    return data_json
 
 
## NOW WE WILL HAVE TO USE THE LIBRARY 'googlmaps' TO CONTINUE

#### PLACES NEARBY (IN A GIVEN POINT)
def nearby_upy(key, upy_ubi,rad):
    '''
    DESCRIPTION: The Funciton is going to search the restaurants that are around the given point
    '''
    INPUT: The input will be be the Key of the API, the ubication of the place in tuple,  and the radio of search that we want
    '''
    OUTPUT: A dictionary in with several keys, 'results' is going to contain 
    '''
    ERROR: In the key, or with the internet
    
    '''
    search = googlemaps.Client(key=token)
    nearby = search.places_nearby(upy_ubi,rad,'restaurant')
    return nearby

#### FINDING A PLACE ID FOR LATER USE 

def g_Find_Place(input_1, input_type, fields, loc, lenguage):
    '''
    DESCRIPTION: The Funciton is going to search what is in the place_id by using the Name as reference, and the location
    INPUT: The input will be a string with the name of the place, the input_type that is tipically 'textquery', and the location of the point
    OUTPUT: The output will be a dictionary with the key 'candidates' and the place_id
    ERROR: In the key, or with the internet
    
    '''
    
    lista = list(loc)
    search = googlemaps.Client(key=token)
    find = search.find_place(input=input_1, input_type='textquery', fields =fields, location_bias='point:{},{}'.format(lista[0],lista[1]), language=lenguage)
    return find
    
#### FINDING THE REVIEWS (MUTIPLE LENGUAGE OPCION)
def find_reviews_2(id_place, leng, reviews):
    '''
    DESCRIPTION: The fucntion will get the reviews of an specific place_id, the code of the language of the reviews, and the thing that we want to search that in this case are the ['reviews'] in brackets 
    ''''
    INPUT: The key of the API, the place_id given by the other funciton, and the language with the word-code
    '''
    OUTPUT: The ouput will be a dictionary with the 'result' key, and to get into the reviews we will need another important key which is 'review'
    '''
    ERROR: In the key, or with the internet
    
    '''
    
    search = googlemaps.Client(key=token)
    find = search.place(place_id='{}'.format(id_place), fields=reviews, language=leng)
    return find

#### FINDING PLACES SIMILAR IN A GIVEN AREA (USING THE PROMINENCE OPTION)

def find_similar_2(ubi,rad):
        '''
    DESCRIPTION: The Funciton is going to give us the restaurants that are like the one selected, the order is going to be by prminence googl's fucntion
   '''
    INPUT: The input will be the ubication of the place, in a tuple, and the radio of comparison.
    '''
    OUTPUT: A dictionary in with several keys, 'results' is going to contain all the informaiton
    '''
    ERROR: In the key, or with the internet
    
    '''
    search = googlemaps.Client(key=token)
    find = search.places_nearby(location=ubi,radius=rad,keyword='restaurant',rank_by='prominence')
    return find
    
    '''
    search = googlemaps.Client(key=token)
    find = search.places_nearby(location=ubi,radius=rad,keyword='restaurant',rank_by='prominence')
    return find