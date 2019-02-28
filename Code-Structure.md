## Guideline to Code Structure
### Major Components

* `Activity`
  * Android Activities, can host fragments or Views or both.
* `Fragment`
  * Android Fragments, can host child fragments or Views or both.
* `Service`
  * Android Service, which runs on the MainThread, allow us to manage any long running operations. By that mean, Any long running operation within service should be executed on the Worker Thread. 
  * Intent Service, which runs on the Worker Thread, allows us to run one time operation and finishes it self.  
* `Dagger Modules`
  * Dagger 2 allows us to create and manage Component Specific Dagger Module which makes maintenance easier for us.
  * All the ViewModels must be injected in to the UI component. 
  * Anything which requires Application Level scope should be declared in the AppLevel Module.
* `ViewModel`
  * There should be only one dedicated ViewModel for each type of UI Component e.g. Each activity, fragment should have their dedicated ViewModel. 
  * ViewModel is an interface/communication bridge between UI Component (Activity/Fragment) and Repositories.   
  * ViewModel can have multiple Repositories as its dependencies. UI Component delegate user actions to ViewModel and Observe the Expected outcome from ViewModel
  * UI component only knows ViewModel and only ViewModel. They have no knowledge of Repositories or Gateways. 
* `Repository`
  * Repository is interface between ViewModel and Gateways. It also wraps the business logic to bind different gateways and let them communicate. 
* `Gateway`
  * Gateway is a component which will mainly responsible to interface with out side app dependencies such as Network Api, Database, SharedPrefs, Files etc.
  * There should be one Gateway dedicated to each dependencies eg. DatabaseGateway, SharedPrefGateway, NetworkGateway. There should be only one SharedPrefGateway for entire app same applies to other gateways as well. In case of Network Gateway, Gateway will be dedicated to baseUrl. 
  * Gateways are consumed by repositories. One Gateway can not have another Gateway as it's dependencies. 
  * Gateways can talk to each other only from Repositories. 
* `Data Classes`
  * 
 
