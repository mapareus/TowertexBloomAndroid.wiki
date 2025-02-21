Welcome to the TowertexBloomAndroid wiki!
# The requirements
1. Marketeer can define 1-5 text inputs in a form 
2. Marketeer can define a title and placeholder for each input of the form 
3. Marketeer can define a text on a submit button 
4. UI/UX for the form  management is not part of the assignment 
5. Forms are in default rendered in alignment with the look and feel of the resulting mobile application. 
6. Marketeer can define (and so over-ride the native) font size, font color, and background of the form (image or color). 
7. The data (users inputs) are tracked back (the library will make an API call) to Bloomreach Engagement when the form is submitted. 
8. The API provides a customizable callback mechanism for successful form submission and one for failed form submission.

# General assumptions and decisions
1. I have decided to NOT extend the existing https://github.com/exponea/exponea-android-sdk, because I want to limit complexity of the assignment given the limited timeframe.
2. In the demo all network responses (with exception of loading images) will be mocked.
3. I have interpreted the requirement 2 in a way that the form definition can have either style defined once for all inputs AND also individually for each input.
4. The styling definitions shall apply only to inputs and not to other parts of the form (e.g. Submit button)
5. I have decided to implement flushing mechanism into submission. There will be a configurable "threshold" parameter. When the user inputs are submitted, they are just stored to the persistence layer and only when the amount of stored items exceed the "threshold" they are all reported at once.
6. I have decided to implement gradle task to be able to publish library to github packages

# Quality strategy
* everything must be covered by UnitTests - I have done at least 100% class coverage of the sdk module in this demo project, but it has to be done more extensively to achieve also 100% method coverage. I generally like to use MockK - not used here.
* each layer and module must expect only interfaces of other layers' and modules' functionality not relying on any individual implementation of those. I was trying to follow such rule in this demo project with some exceptions, where the abstraction would require more time to implement.

# Development steps with comments
## Network layer
1. In SDK's "network" package I have created UIConfigurationForm which describes the expected response of a network when SDK asks for UI form. It uses internally UIConfigurationText which describes individual user input and UIConfigurationStyle which describes all possible styling information for an element. The style assigned on level of UIConfigurationForm should be used as a default one if the individual UserInput does not define its own. The model is intended to be platform agnostic as platform specifics should be handled in another module. Possible future extensions of the module should happen via extending UIConfigurationForm or UIConfigurationStyle.
- The example of the payload we expect from backend:
`{
       "textInputs":[
          {
             "title":"Username",
             "placeholder":"Enter your username",
             "style":{
                "fontSizeSP":14,
                "fontColorHex":"#FFFFFF",
                "backgroundColorHex":"#000000",
                "backgroundImageUrl":"https://content.sportslogos.net/logos/6/5120/thumbs/512019262015.gif"
             }
          },
          {
             "title":"Password",
             "placeholder":"Enter your password"
          }
       ],
       "submitButtonLabel":"Submit2",
       "style":{
          "fontSizeSP":16,
          "fontColorHex":"#000000",
          "backgroundColorHex":"#FFFFFF",
          "backgroundImageUrl":"https://content.sportslogos.net/logos/6/221/thumbs/hj3gmh82w9hffmeh3fjm5h874.gif"
       }
    }`
2. I have created model for reporting user inputs as POST payload - UserInputPost
3. I have created general model classes to handle network: BloomApiErrorResponse, BloomApiErrorType and BloomApiResult
4. I have created mocked UIConfigurationForm instances and corresponding HttpEngine which does return the mocked data
5. I have created http client services to cover retrieving of UIConfigurationForm - ConfigurationApiContract - and its implementation - ConfigurationApi
6. I have created http client services to cover reporting of UserInputPost - ReportingApiContract - and its implementation - ReportingApi
7. I have created BloomApi to encapsulate all network apis of the sdk, where each set of services is implemented by delegation, so the api is structured to parts.
8. I have created BloomApiBuilder to allow construction of the network api while hiding all implementation details of the construction behind builder methods.
9. I have created JUnit tests to cover network layer
10. I have created Github Action to automatically run the unit tests
## Persistence layer
1. I have made a Room model for the UserInput. I have decided to make ids autogenerated, because I believe that even a combination of all other parameters cannot guarantee uniqueness. That also means that the SDK does not handle duplication of user inputs explicitly leaving that on backend.
2. I have made a BloomDaoContract to specifify database public interface and its implementation BloomDao
3. I have made BloomDatabase with its builder
4. I have made JsonDataStoreContract to specify how client shall retrieve the UIConfigurationForm.
5. I have made an implementation of that contract JsonDataStore, which is using device's preferencesDataStore to store UIConfigurationForm in JSON format. Originally I thought to use Room for that as well, but as the UIConfigurationForm is meant to be extendable and also we always need to persist only one instance of it, the model agnostic persistence as JSON in preferencesDataStore is prefereable.
## Sdk layer
1. I have created the BloomSDKConfiguration which at the moment only allows configuration of the flushing "threshold" parameter.
2. I have created the ConfigurationSdkContract to specify how client should retrieve UI configuration from SDK and its implementation ConfigurationSdk. While I didn't want to force user to wait on network every time, the already stored JSON is provided and client can decide to wait on update or just accept the cached one.
3. I have created the ReportingSdkContract to specify how client should report user inputs providing the ability to specify their own successCallback and failureCallback. I have created the implementation of this contract - ReportingSdk, which implements the flushing mechanism, so the user inputs are send to network api only when their amount exceeds configured amount.
4. I have created BloomSdk to encapsulate all apis of the sdk, where each set of services is implemented by delegation, so the api is structured to parts.
5. I have created BloomSdkBuilder to allow construction of the sdk while hiding all implementation details of the construction behind builder methods.
6. I have created AndroidInstrumentation unit test to cover whole SDK functionality.
## Sdk compose layer
1. I have decided to create separate module to cover Android specific code, so the SDK remains platform agnostic. To achieve that completely I would have to carve out also Room and preferencesDataStore both of which requires Android context, however I have decided not to address this problem now.
2. I have created composable function UserInputsScreen. It accepts composable Modifier and SDKConfiguration object from its caller. Originally I have built the composable function using MVVM but the view model needs to be instantiated by a proper viewModelStore which would require additional handling while it is in another module, thus I have decided to write the composable more low-level leaving the MVVM for future.
## App layer
1. I have created a Hello World app module
2. I have added a FloatingActionButton.
3. I have created BloomNavHost specifying that when a user clicks on the FloatingActionButton it should show screen defined by the sdkComposable module.
