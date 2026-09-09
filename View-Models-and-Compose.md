* View Model

   ```
   @HiltViewModel
      class MotivationViewModel @Inject constructor(
         private val repository: MotivationRepository
      ) : ViewModel() {

      private val _uiState = MutableStateFlow(MotivationUiState())
      val uiState = _uiState.asStateFlow()

      fun loadQuote() {
         viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true, error = null) }
            try {
               val newQuote = repository.getRandomQuote()
               _uiState.update { it.copy(quote = newQuote, isLoading = false) }
            } catch (e: Exception) {
               _uiState.update { it.copy(isLoading = false, error = "Error.") }
            }
         }
      }
   }
   ```
   
      * `@HiltViewModel` - tells Hilt library that this class is a view model to manage
      * Hilt will create the view model and provide dependencies
      * `@Inject constructor(...)` tells Hilt how to build the class

* **StateFlow**
   * special kind of data stream that always has a current value
   * when you collect a state flow, you get the current value then get new values every time state changes
* **ViewModelScope** - coroutine scope linked to the view model's life
   * code runs on a background thread
   * when view model is destroyed, the coroutine is automatically cancelled
* update function updates the state safely
* Connection to the UI

   ```
   @Composable
   fun MotivationScreen(viewModel: MotivationViewModel = hiltViewModel()) {
      val state by viewModel.uiState.collectAsState()

      Column {
         if (state.isLoading) {
            CircularProgressIndicator()
         } else state.quote?.let { quote ->
            Text(quote.text)
            Text("- ${quote.author}")
         }
      }
   }
   ```
   * `hiltViewModel()`
      * gets the view model from Hilt
      * creates the view model or returns an existing one
   * `collectAsState()` - converts the StateFlow into a compose `State` object