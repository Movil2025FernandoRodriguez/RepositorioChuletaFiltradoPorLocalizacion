# Pasos para completar el ejercicio de API Service

## Lo primero que hay que hacer es crear los DTO´s con los campos del JSON

```kotlin
    @Serializable
    data class RickAndMortyResponse(
        @SerialName(value="info") val pageInfo: PageInfo,
        @SerialName(value="results") val results: List<RickAndMortyCharacterDto>
    )
    
    
    @Serializable
    data class PageInfo(
        @SerialName(value="count") val count: Int,
        @SerialName(value="pages") val pages: Int,
        @SerialName(value="next") val next: String?,
        @SerialName(value="prev") val  prev: String?
    )
    
    
    @Serializable
    data class RickAndMortyCharacterDto(
        @SerialName(value="id") val id: Int,
        @SerialName(value="name") val name: String,
        @SerialName(value="status") val status: String,
        @SerialName(value="species") val species: String,
        @SerialName(value="location") val location : LocationDto
    )
    
    // Este lo he hecho por que he querido filtrar por la localización
    @Serializable
    data class LocationDto(
        @SerialName(value = "name") val name : String
    )
```

## Una vez hechos los DTO´s, hay que añadir los metodos al API Service. En este caso es RickAndMortyApiService.
```kotlin

interface RickAndMortyApiService {

    @GET("character")
    suspend fun getCharacters(): RickAndMortyResponse

    @GET("character")
    suspend fun getCharactersByPage(@Query("page") page: Int): RickAndMortyResponse


    @GET("character/{id}")
    suspend fun getCharacterById(@Path("id") id : Int) : RickAndMortyCharacterDto

}
```

## Una vez hecho el API Service, hay que añadir los metodos alRepository.kt, en este caso es RickAndMortyRepository.kt

```kotlin
object RickAndMortyRepository {

    private val baseUrl = "https://rickandmortyapi.com/api/"

    //Empezamos a inicializar primero Retrofit, siempre lazy.
    private val retrofit: Retrofit by lazy {
        Retrofit.Builder()
            .addConverterFactory(Json {
                ignoreUnknownKeys = true
                coerceInputValues = true
            }.asConverterFactory("application/json".toMediaType()))
            .baseUrl(baseUrl)
            .build()
    }

    // Aqui hay que cambiar el RickandMortyApiService por el correspondiente del ejercicio
    private val retrofitService: RickAndMortyApiService by lazy {
        retrofit.create(RickAndMortyApiService::class.java)
    }

    suspend fun getCharacters() = retrofitService.getCharacters()
    // En RickAndMortyRepository.kt
    suspend fun getCharactersByPage(page: Int) = retrofitService.getCharactersByPage(page)

    suspend fun getCharacterById(id: Int) = retrofitService.getCharacterById(id)

}
```


## Compruebo si tengo que modificar algo dentro del UiState, en este caso CharacterScreenUiState.kt

```kotlin

data class CharacterScreenUiState (
    val characters: List<RickAndMortyCharacterDto> = emptyList(),
    val pageUI : PageInfo = PageInfo(0, 0, null, null),
    val currentState: RequestStatus = RequestStatus.Idle,
    val currentPage: Int = 1
)

sealed interface RequestStatus{
    object Loading: RequestStatus
    data class Success(val characters: List<RickAndMortyCharacterDto>) : RequestStatus
    object ErrorState : RequestStatus
    object Idle: RequestStatus
}
```

## Si queremos filtrar los resultados por alguno de los campos que tenga el personaje en el Json, en este caso por la localización,
## tenemos que poner esto dentro del Screen

### Linea 102 del CharacterScreen

````kotlin
is RequestStatus.Success -> {

                // Filtra por localización seleccionada a los personajes
                val filteredCharacters = status.characters.filter { character ->
                    uiState.currentLocation == "Todas" || character.location.name == uiState.currentLocation
                }

                // Lista en cuadrícula de 2 columnas
                LazyVerticalGrid(
                    columns = GridCells.Fixed(2),
                    verticalArrangement = Arrangement.spacedBy(12.dp),
                    horizontalArrangement = Arrangement.spacedBy(12.dp),
                    modifier = Modifier.fillMaxSize()
                ) {


                    items(filteredCharacters) { character ->
                            CharacterItem(
                                character = character,
                                page = uiState.currentPage
                            )
                        }

                }
````